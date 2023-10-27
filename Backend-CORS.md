If the backend and frontend are not on the same origin, it'll be encountered CORS (Cross-Origin Resource Sharing) issues.

"Origin" in the context of web security is defined by the combination of protocol (http or https), domain (or hostname), and port. Two URLs have the same origin if and only if these three parts are identical.

So, when we say "if backend and frontend are not on the same origin", it means:

- They might be served from different domains or subdomains.
- They might be using different protocols.
- They might be on the same domain but different ports.

Solutions:
- Use CORS on Backend
- Proxy through Frontend Development Server
- Use Same Port & Different Routes

## Use CORS on Backend
- install CORS middleware in your backend (if using Express.js)
```
npm install cors
```

- Use the middleware in Express app
```js
const cors = require('cors');

// ...

app.use(cors());  // This will allow all origins.
```

## Customizing CORS
```js
const corsOptions = {
    origin: 'http://localhost:3000', // Only allow requests from this origin
    optionsSuccessStatus: 200,
    methods: "GET,HEAD,PUT,PATCH,POST,DELETE",
    allowedHeaders: ['Content-Type', 'Authorization'],
};

app.use(cors(corsOptions));
```