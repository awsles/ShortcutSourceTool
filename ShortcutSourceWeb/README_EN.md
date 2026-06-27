 

# Shortcut command source code Tool-front End
 
 This is the front-end project of the shortcut command source code tool, which is used to parse and display the iOS shortcut command source code. The application can process responses in JSON and XML formats. 
 
 ## Features
 
 -Get the source code of the shortcut command through the iCloud link
 -Support JSON and XML format output
 -Visually display the key information and action list of shortcut commands
 -Provide download and copy functions
 -Responsive design, suitable for various equipment
 
 ## Technology stack
 
 - React. js
 - TypeScript
 - Vite
 - Tailwind CSS
 
 ## Install and run
 
 ### Precondition
 
 - Node. js 16+
 -pnpm (recommended) or npm
 
 ### Install dependency
 
 ```bash
 pnpm install
 ```
 
 ### Configure environment variables
 
 The project uses environment variables for configuration. copy`. env. The`example' file is`. env` and modify it as needed：
 
 ```bash
 cp . env. example . env
 ```
 
 Description of main configuration items：
 
 -`VITE_API_BASE_URL`: The basic URL of the API service
 -'VITE_DEFAULT_FORMAT`: Default output format (json or xml)
 -'VITE_APP_TILE`: Application title
 -'VITE_APP_SUBTILE`: Application subtitle
 -'VITE_ENABLE_WEB_EXPORT`: Whether to enable the Web export function
 
 ###Run in development mode
 
 ```bash
 pnpm dev
 ```
 
 access http://localhost:5173 You can preview the app. 
 
 ### Build the production version
 
 ```bash
 pnpm build
 ```
 
 The built file will be located in the `dist` directory. 
 
 ## Project structure
 
 ```
 src/
  ─── assets/#Static resource file
  ─── components/# React components
  ───utils/# Tool functions and parsing logic
  ├── App. tsx # Main application component
  ├── App. css# Apply style
  ├── config. ts# configuration file
  ├── main. tsx# Application entry
  └── index. css # Global style
 ```
 
 ## Deploy
 
 This project supports deployment to Cloudflare Pages. The configuration file is located in'wrangler. toml`. To deploy to Cloudflare Pages, you can：
 
 ```bash
 pnpm build
 wrangler pages deploy dist
 ```
 
 Or configure the automatic deployment of GitHub Actions, the configuration file is located in`. github/workflows/deploy. yml`. 
 
 ## Cross-domain troubleshooting
 
If you encounter a CORS (cross-domain resource sharing) error during the development process, it may be because of an API server configuration problem. Common errors include：
 
 1.  The Access-Control-Allow-Origin header contains multiple values
 2.  The CORS header is added repeatedly
 
 solution：
 
 1.  Make sure that Nginx (or other server) only adds the CORS header once
 2.  If you use Cloudflare, check the SSL/TLS mode, it is recommended to use the "Full" or "Full (Strict)" mode
 3.  Consider setting the API domain name to DNS-only mode (gray cloud mode) to avoid Cloudflare proxy
 
 ## Contribution guide
 
 Welcome to contribute code or submit questions! Please make sure：
 
 1.  Create a new branch for feature development
 2.  Follow the code style of the project
 3.  Run the test before submitting
 4.  Create a detailed PR description
 
 ## License
 
 MIT