If you want to locally run Docker just as it is in production, here are the steps to do so:

1. Temporarily edit your `Dockerfile` to change PORT to 3000
2. Build the image: `docker build --target deployment -t hostedgpt-deployment:latest .`
3. Temporarily edit your `compose.yml` file to:
* Remove the `volumes:` section
* Remove the whole `build:` block and replace with `image: hostedgpt-deployment:latest`
* Add this to the `environment:` section: `RAILS_ENV=production` and `RAILS_FORCE_SSL=false` and `SECRET_KEY_BASE=[copy from Render]`
4. Temporarily edit `production.rb` to comment out `config.force_ssl = true`
5. Run `docker compose up` and everything should start
6. Visit http://localhost:3000 but if you are incorrectly redirected to http:// try it in incognito, if you still are redirected then within Chrome go to chrome://net-internals/#hsts and within the "Delete domain security policies" search for "localhost" and Delete. Then try again.