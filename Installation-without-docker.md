### Prerequisites
- git
- Node.js >= v14.0.0

### Downloading source code
```sh
git clone https://github.com/pawelmalak/flame
cd flame

# installing dependencies (it might take some time)
npm run dev-init
```

### Building client
```sh
cd client
npm run build
```

Then create `data` and `public` directories in root directory of the project. Move all content of `client/build` to `public` directory.

### Running
Edit `.env` file in root directory - change `NODE_ENV` variable to:
```sh
NODE_ENV=production
```

Start Flame with:
```sh
node server.js
```

Wait till server starts. You should get following logs in the terminal:
```sh
Socket: listen
Server is running on port 5005 in production mode
Connected to database
All models were synced
Initial config created
```

Flame is now running. Visit it at `localhost:5005`