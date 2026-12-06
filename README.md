# divisiblebyzero.com

The compiled stylesheet in `public/css/divisiblebyzero.css` is committed and deployed as-is, so rebuild it with `dist` after changing any classes.

## Testing

To run the development environment:

    npm run dev

Or, without Node installed locally (fish):

    docker run --rm -it -p 8080:8080 -v (pwd):/app -w /app node:24-alpine sh -c "npm ci && npm run dev"

You can now navigate to http://localhost:8080 for testing.

## Building

To build for distribution:

    npm run dist

Or, without Node installed locally (fish):

    docker run --rm -v (pwd):/app -w /app node:24-alpine sh -c "npm ci && npm run dist"
