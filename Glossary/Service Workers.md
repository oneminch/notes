> [!quote] MDN
> A Service Worker is an event-driven [worker](https://developer.mozilla.org/en-US/docs/Web/API/Worker) registered against an origin and a path. It takes the form of a [[JavaScript]] file that can control the web page/site that it is associated with, intercepting and modifying navigation and resource requests, and caching resources...

- It's a JavaScript script that runs in the background, separate from a web app's main thread.
- It acts as a middleman between an application and the network, allowing it to intercept requests and control how resources are loaded.
- **Used for**
    - Offline functionality: Let users access previously cached content without internet.
    - Performance: Serve cached files instead of repeatedly downloading them.    
    - Network reliability: Provide cached fallback responses when the network fails.
    - Push notifications: Receive notifications even when the web app isn't actively open.
- Requires HTTPS (localhost is allowed).
- Cannot directly manipulate the DOM.
- Runs independently of the main JavaScript thread.
- The browser can stop and restart it as needed.

## Example: Cache a request

```javascript
// main.js
navigator.serviceWorker.register("/sw.js");
```

```javascript
// sw.js
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((cached) => {
      return cached || fetch(event.request);
    })
  );
});
```

- This checks whether a requested resource exists in the browser cache. If it does, return it. Otherwise, fetch it from the network.
