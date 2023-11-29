# Node.js Simple HTTP Server Documentation

The provided script (`index.js`) runs a simple Node.js HTTP server which listens to the specified port in your local machine.

## Prerequisites

You need to have [Node.js](https://nodejs.org/en/download/) installed in your system to run this script. 

## Quick Start

1. First, save the script as `index.js` (if not saved already) in a directory of your choice.

2. Open your terminal and navigate to the directory containing the `index.js` file.

3. Run the server script with the command:

```bash
node index.js
```

4. After running the command, if everything is set up correctly, you should see the message:

```bash
Server running at http://localhost:3000/
```

This means your server is running and listening to port 3000.

5. You can now open your browser and go to `http://localhost:3000` to connect to the server.

## Configuration

The server listens by default on port 3000. If you want to use a custom port, you can change the `port` variable in the script:

```javascript
const port = YOUR_CUSTOM_PORT;
```

Replace `YOUR_CUSTOM_PORT` with your desired port number.

## Request Handling

This server responds with a status code of 200 to every incoming request and then immediately closes the connection as there're no contents to serve. If you want the server to serve contents, you will need to modify the `createServer` callback function with your desired functionality.

For instance,

```javascript
const server = http.createServer((req, res) => {
 res.statusCode = 200;
 res.setHeader('Content-Type', 'text/html');
 res.end('<h1>Hello, World!</h1>');
});
```

This modification will allow your server to respond with a "Hello, World!" HTML message to every incoming request.

Keep in mind that server development heavily depends on the specific requirements of your project, so the `createServer` callback function needs to be customized based on your needs.

Remember to always restart your server after making any changes to the script for the changes to take effect.
