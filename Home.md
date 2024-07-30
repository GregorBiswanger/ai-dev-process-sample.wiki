# Server.js Documentation

This is a simple script that creates an HTTP server using Node.js `http` module and listens to requests on port 3000. When the server gets a request, it sends back a response containing a 'Hello World' message.

## Usage

1. Make sure Node.js is installed on your computer, if not installed download it from [Node.js official site](https://nodejs.org/).

2. Save the script into a file named `index.js`.

3. Open your terminal and navigate to the directory where you saved `index.js` file.

4. Start the server:
 ```sh
 node index.js
 ```
 
 You should see a message that says `Server running at http://localhost:3000/`.

5. Open up a browser and go to `http://localhost:3000/`. You should see a plain text message that says `Hello World`.

## HTTP Server Configuration

You can modify several aspects of the server:

- **Port:** The port the server listens on is set to 3000 as a constant at the top of the script. You can change `const PORT = 3000;` to any port you want your server to listen on.
- **Response Content:** The server responds with 'Hello World' in plain text. You can change the `res.end('Hello World\\n');` line to send back different content.

## Troubleshooting

In case you're having trouble starting up the server, here are a few things to check:

- Verify that Node.js is properly installed. In the terminal, type `node -v`. This should print a version number so you’ll be able to see that Node is installed.

- Check the terminal where you ran `node index.js`, if the server is already running, it would not start up again. In that case, stop the server by pressing `Ctrl+C` in the terminal where the server is running and try starting it again.

- Make sure nothing else is running on the port your server is listening on (default: 3000). You can choose a different port if the default one is being used.
