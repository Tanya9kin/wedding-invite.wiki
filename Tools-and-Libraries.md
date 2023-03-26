# React
* create-react-app is not a good starting point for an actual production ready project. It's good as a starting point for learning, but while using it I came across a bunch of problems when installing other packages to include more capabilities.

## ReactDOMClient
* The newest version of it, will look something like this in the index.js file:
`const rootNode = document.createElement("div");
rootNode.id = "root";
document.body.appendChild(rootNode);

const root = ReactDOMClient.createRoot(document.getElementById("root"));

root.render(
  <React.StrictMode>
    <RouterProvider router={router} />
  </React.StrictMode>
);`

The first 3 lines I added since I wanted to create the html file using the htmlWebpackPlugin, instead of having a template html. Not necessary, but worked well for me. I saw a lot of implementations for adding the code, and for now I can't say I fully understand them, it will be a mission for a later date to understand what "hydrateRoot" means and why in this case I needed to use "creatRoot" and "render" instead. 

## babel
* Is a tool for loading JS files that have JSX in them. Super important to add it, or else the React code won't work. 
In the webpack config file I needed to add these lines:
`module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: [
              ["@babel/preset-env", { targets: "defaults" }],
              [
                "@babel/preset-react",
                {
                  runtime: "automatic",
                },
              ],
            ],
          },
        },
      },`

## Routes

# Webpack
* A build tool that bundles all the files together, has a lot of cool features and plugins. Some of which I will include here. 


## loaders

## HtmlWebpackPlugin

# Netlify

## Netlify Large Media Storage (LMS)

### Git LMS

# i18next

# Most Important Lesson:
Sometimes you just have restart your computer, open a new project and start over. And that's OK.

## Second Most Important Lesson:
Each library has a bunch of ways of using it, and you should stick to one of them, see if it works, and only then change everything because you saw a more efficient way. 