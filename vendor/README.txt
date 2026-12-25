Place Matter.js 0.19.0 here as `matter.min.js` for 100% offline / file:// use:

  curl -L https://cdnjs.cloudflare.com/ajax/libs/matter-js/0.19.0/matter.min.js -o matter.min.js

Until `matter.min.js` is present in this folder, `index.html` automatically falls back
to loading Matter.js 0.19.0 from cdnjs when you have an internet connection.
