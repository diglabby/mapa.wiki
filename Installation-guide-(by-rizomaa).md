
## Local database
 ### Required tools:
* git
* Node.js version 6.x
* npm version 3.x or Yarn

For checking type`<tool name> --version` (for example, `nodejs --version`) in terminal - version number will be shown if installed: if tool is missed, install it using `sudo <tool name> install`


1. Get last changes from repo `sudo git clone https://github.com/diglabby/mapa.git <project-name>` (we should define branch we use for development) `<project-name>` - **name** future **folder** as you wish
2. Deploy last version OpenfairDB. Download the version and unpack it in `<project-name>` **directory** https://github.com/slowtec/openfairdb/releases/download/v0.5.5/openfairdb_v0.5.5.x86_64-unknown-linux-musl.tar.xz
3. Seed some content to the DB by getting the file from the archive https://github.com/flosse/openfairdb/files/2511314/openfair.db.zip and unpack it in `<project-name>` **directory**
4. Launch OpenfairDB <br>
`RUST_LOG=info ROCKET_PORT=6767 DATABASE_URL=openfair.db ./openfairdb` <br>
from `<project-name>` **directory**. be sure **openfair.db** and **openfairdb** files should be in the `<project-name>` **directory**. 
5. Change the [file](https://github.com/goodmap/goodmap-old/pull/583/commits/b5d967c752df4b2e138e30fdbeb7101b5354be1c) `webpack.config.babel.js` and [this](https://github.com/goodmap/goodmap-old/pull/583/commits/57cb6aa7bfe590130b93ed1236b7bf88ee8dac1a) `src/constants/URLs.js` by following appropriate commits are under links.
6. After use `yarn` (or `npm`) to build the project. Use `sudo yarn install && sudo yarn start`
7. Go to web-browser and launch the application through https://0.0.0.0:8080/