# Backend access
When there is the REACT_APP_ prefix in .env root file, it will be embedded into the build, and can be accessible in code.
```
REACT_APP_API_BASE_URL=http://localhost:5000
```

```js
const API_BASE_URL = process.env.REACT_APP_API_BASE_URL;
```
