> NOTE: these steps require a running docker engine and locally installed docker compose.  If you don't want to install a docker engine, you can always use https://getcarina.com :)

1. Create a new directory (repose-try)
2. Clone https://github.com/dimtruck/repose_playground_backend to repose-try/repose_playground_backend
3. Navigate to repose-try/repose_playground_backend and run sbt docker:publishLocal
3. Clone https://github.com/rackerlabs/repose_playground to repose-try/repose_playground
4. Copy repose-try/repose_playground_backend/docker-compose.yaml to repose-try
5. Run `cd repose-try && docker-compose up -d`
6. You should now be able to navigate to http://<ip> and see the running application.