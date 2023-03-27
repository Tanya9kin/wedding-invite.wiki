# React
* create-react-app is not a good starting point for an actual production ready project. It's good as a starting point for learning, but while using it I came across a bunch of problems when installing other packages to include more capabilities.

## ReactDOMClient
* The newest version of it, will look something like this in the index.js file:

      const rootNode = document.createElement("div");
      rootNode.id = "root";
      document.body.appendChild(rootNode);

      const root = ReactDOMClient.createRoot(document.getElementById("root"));

      root.render(
      <React.StrictMode>
         <RouterProvider router={router} />
      </React.StrictMode>
      );


The first 3 lines I added since I wanted to create the html file using the htmlWebpackPlugin, instead of having a template html. Not necessary, but worked well for me. I saw a lot of implementations for adding the code, and for now I can't say I fully understand them, it will be a mission for a later date to understand what "hydrateRoot" means and why in this case I needed to use "creatRoot" and "render" instead. 

## babel
* Is a tool for loading JS files that have JSX in them. Super important to add it, or else the React code won't work. 
In the webpack config file I needed to add these lines:

      module: {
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
                   }

## Routes

# Webpack
* A build tool that bundles all the files together, has a lot of cool features and plugins. Some of which I will include here. 
* Having three files: `webpack.common.js`, `webpack.prod.js`, `wepback.dev.js` is a great way to manage the different properties needed for both production and development. 

## loaders
* It's important, when using webpack to have a rule for each file type, although I am not sure yet why that is (meaning, I don't know what the different types of loaders are, what is the difference and so on).
For the time being, this project uses:

          {
            test: /\.css$/i,
            use: ["style-loader", "css-loader"],
          },

And has  a rule for all other files like so:

           {
             test: /\.txt$/i,
             type: "asset/source",
           },
           {
             test: /\.(png|svg|jpg|jpeg|gif|ico)$/i,
             type: "asset/resource",
           },
           {
             test: /\.(woff|woff2|eot|ttf|otf)$/i,
             type: "asset/resource",
           },
         ],
       },
       resolve: {
         extensions: ["*", ".js", ".jsx"],
       },

## [HtmlWebpackPlugin](https://github.com/jantimon/html-webpack-plugin)
* Used this to make the html file from which the website begins loading. 
`plugins: [
    new HtmlWebpackPlugin({
      title: "💃Tanya & Daniel🕺",
      favicon: "./favicon.ico",
    }),
  ],`
* There are a bunch more properties, would like to learn about the way to use a template, but this will wait for the next project.
[Official documentation on webpack docs](https://webpack.js.org/plugins/html-webpack-plugin/)

# Netlify
* Used Netlify from their website to deploy the site.
* Had a problem at first with deployment from a local file, for some reason while building the site on their servers, it couldn't find some files. After three days of dealing with this, I started the project from scratch and was able to deploy it from a Git repository.

## [Netlify Large Media Storage](https://docs.netlify.com/large-media/overview/?_ga=2.27215033.544229154.1679755409-1992629208.1678352899) (LMS)
* To be able to have large files that don't inflate my main deployment file, I decided to use Nelify's LMS which works with git lms. 
### The steps involved in this:
* [Requirments](https://docs.netlify.com/large-media/requirements-and-limitations/)
** [Netlify CLI setup](https://docs.netlify.com/cli/get-started/)
** Also needed to find how to add environment variables in windows, [more on this here](https://www3.ntu.edu.sg/home/ehchua/programming/howto/Environment_Variables.html)
** `gh auth login` can only by called from the windows terminal, and not from the git bash terminal
* [Setup](https://docs.netlify.com/large-media/setup/)
* Bonus: [Transform images](https://docs.netlify.com/large-media/transform-images/)
All of this didn't work to push the changes without having [Git Credential Manager](https://github.com/git-ecosystem/git-credential-manager/blob/main/README.md) set up, since it needs a login to git, and the regular prompt to login in the terminal is not supported anymore.
([Found the solution here](https://github.com/git-lfs/git-lfs/issues/1159))

# i18next
A library that helps add multi language support, and is considered an industry standard. 
[Video tutorial](https://www.youtube.com/watch?v=w04LXKlusCQ&ab_channel=Classsed)
### [Steps](https://www.i18next.com/overview/getting-started):
1. `npm install react-i18next i18next`
2. Add the code from the Basic sample into `index.js` file
3. `npm install i18next-browser-languagedetector`
4. `npm install i18next-http-backend`


# Some smaller additions:
### [Normalize.css](https://necolas.github.io/normalize.css/)
CSS code that normalizes the style of all browsers to one standard, so that the site will look good on all browsers. 
I imported it at the beginning of the main CSS file in the project, so that this is the first thing to load.
### [Flags API](https://flagsapi.com/#quick)
Was the first thing I used to add a flag icon, but later on used the `flag-icon` library.


# Most Important Lesson:
Sometimes you just have restart your computer, open a new project and start over. And that's OK.

## Second Most Important Lesson:
Each library has a bunch of ways of using it, and you should stick to one of them, see if it works, and only then change everything because you saw a more efficient way. 