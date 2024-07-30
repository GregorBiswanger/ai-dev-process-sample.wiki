# Programmer Jokes Server Documentation

The provided source code sets up a simple HTTP server in Node.js that returns programming related jokes. This guide outlines on how to run this server and how to use it.

## Requirements

- Node.js installed on your system

## Running the Server

To start the server, navigate to the directory containing `index.js` in your terminal and run:

```bash
node index.js
```

This will start the server on http://localhost:3000.

## Using the Server

The server has two routes:

#### 1. `GET /`

Provides a default response.

**CURL command:**

```bash
curl http://localhost:3000/
```

**Response:**
```
Hello World
```

#### 2. `GET /jokes`
Returns a random programming related joke.

**CURL command:**

```bash
curl http://localhost:3000/jokes
```

**Response:**
A random joke from the `jokes` array, for example:
```
Why do Java developers wear glasses? Because they don't see sharp.
```

If you want to add more jokes, add them to the `jokes` array in `index.js` file.

## Conclusion

This documentation should provide enough information to start the jokes server, make requests, and customize it to your needs. Remember to restart the server whenever you make changes to `index.js`.

For any issues, refer to Node.js or HTTP module's official documentation.
