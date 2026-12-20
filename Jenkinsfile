pipeline {
    agent { label 'linux-agent' }   // no agent connected yet? use: agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    environment {
        IMAGE = 'razibul93/flask-attendance-app'
        NET   = 'bg_net'
    }

    stages {
        stage('Unit tests') {
            steps {
                sh '''
                  docker build --target tester -t flask-attendance-tester:$BUILD_NUMBER .
                  docker run --rm flask-attendance-tester:$BUILD_NUMBER
                '''
            }
        }

        stage('Build & push image') {
            steps {
                script {
                    env.TAG = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
                }
                sh 'docker build --target production -t $IMAGE:$TAG -t $IMAGE:latest .'
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                 usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                      echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                      docker push $IMAGE:$TAG
                      docker push $IMAGE:latest
                      docker logout
                    '''
                }
            }
        }

        stage('Infra: network + MySQL') {
            steps {
                withCredentials([string(credentialsId: 'mysql-root-password', variable: 'DB_PASS')]) {
                    sh '''
                      set -e
                      mkdir -p "$HOME/bluegreen/nginx"
                      docker network inspect $NET >/dev/null 2>&1 || docker network create $NET

                      if ! docker ps -a --format '{{.Names}}' | grep -qx mysql-db; then
                        docker run -d --name mysql-db --network $NET --restart unless-stopped \
                          -e MYSQL_ROOT_PASSWORD="$DB_PASS" -e MYSQL_DATABASE=attendance_db \
                          -v mysql_data:/var/lib/mysql mysql:8.0
                      fi
                      docker start mysql-db >/dev/null

                      for i in $(seq 1 30); do
                        docker exec mysql-db mysqladmin ping -h 127.0.0.1 --silent && break
                        echo "Waiting for MySQL... ($i)"; sleep 5
                      done
                    '''
                }
            }
        }

        stage('Deploy to idle color') {
            steps {
                withCredentials([string(credentialsId: 'mysql-root-password', variable: 'DB_PASS')]) {
                    sh '''
                      set -e
                      BG="$HOME/bluegreen"
                      ACTIVE=$(cat "$BG/active_color" 2>/dev/null || echo none)
                      if [ "$ACTIVE" = "blue" ]; then IDLE=green; else IDLE=blue; fi
                      echo "$IDLE" > "$BG/idle_color"
                      echo "Live: $ACTIVE  ->  deploying $TAG to: $IDLE"

                      docker rm -f flask-app-$IDLE 2>/dev/null || true
                      docker run -d --name flask-app-$IDLE --network $NET --restart unless-stopped \
                        -e DB_HOST=mysql-db -e DB_USER=root -e DB_PASSWORD="$DB_PASS" \
                        -e DB_NAME=attendance_db $IMAGE:$TAG
                    '''
                }
            }
        }

        stage('Health check') {
            steps {
                sh '''
                  IDLE=$(cat "$HOME/bluegreen/idle_color")
                  for i in $(seq 1 12); do
                    if docker exec flask-app-$IDLE python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/healthcheck', timeout=3)"; then
                      echo "flask-app-$IDLE is healthy"; exit 0
                    fi
                    echo "Not healthy yet ($i)"; sleep 5
                  done
                  echo "Health check FAILED - traffic stays on the old version"
                  docker logs --tail 50 flask-app-$IDLE || true
                  docker rm -f flask-app-$IDLE
                  exit 1
                '''
            }
        }

        stage('Switch traffic') {
            steps {
                sh '''
                  set -e
                  BG="$HOME/bluegreen"
                  IDLE=$(cat "$BG/idle_color")
                  ACTIVE=$(cat "$BG/active_color" 2>/dev/null || echo none)

                  cat > "$BG/nginx/default.conf" <<'EOF'
server {
    listen 80;
    location / {
        proxy_pass http://flask-app-COLOR:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF
                  sed -i "s/COLOR/$IDLE/" "$BG/nginx/default.conf"

                  if docker ps --format '{{.Names}}' | grep -qx bg-nginx; then
                    docker exec bg-nginx nginx -t
                    docker exec bg-nginx nginx -s reload
                  else
                    docker rm -f bg-nginx 2>/dev/null || true
                    docker run -d --name bg-nginx --network $NET --restart unless-stopped \
                      -p 80:80 -v "$BG/nginx:/etc/nginx/conf.d:ro" nginx:1.27-alpine
                  fi

                  echo "$IDLE" > "$BG/active_color"
                  echo "Traffic switched to $IDLE"

                  if [ "$ACTIVE" != "none" ] && [ "$ACTIVE" != "$IDLE" ]; then
                    docker stop flask-app-$ACTIVE || true   # kept (stopped) for quick rollback
                  fi
                '''
            }
        }
    }

    post {
        success { echo "Live version: ${env.TAG}" }
        always  { sh 'docker image prune -f || true' }
    }
}
