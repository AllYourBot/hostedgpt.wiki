If you want to locally run Docker just as it is in production, here are the steps to do so:

1. Temporarily edit your `Dockerfile` to change PORT to 3000
2. Build the image: `docker build --target deployment -t hostedgpt-deployment:latest .`
3. Temporarily edit your `compose.yml` file to:
  * Remove the whole `build:` block and replace with `image: hostedgpt-deployment:latest`
4. stuff