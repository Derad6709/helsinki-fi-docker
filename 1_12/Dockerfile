FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl && curl -sL https://deb.nodesource.com/setup_16.x | bash && apt install -y nodejs && npm install -g serve
COPY . .
RUN npm install
RUN npm run build
EXPOSE 5001
ENTRYPOINT ["serve", "-s", "-l", "5001", "build"]