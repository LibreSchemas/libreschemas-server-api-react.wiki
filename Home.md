# LibreSchemas Server API using React Next.js Wiki
The LibreSchemas project is a collection of Free and Open Source Software (FOSS), under various Copyleft licenses, that are designed to help those who identify as Neurodivergent. Libre means being “free, having liberty, at liberty” in Spanish and French. The mission of the LibreSchemas project is to create and make FOSS that the Neurodiverse community finds helpful as well as making it accessible for the community to new learn skills and contribute for the benefit of all Neurodiverse people. More information about LibreSchemas can be found at [LibreSchemas.org](https://libreschemas.org/).

## Getting started with LibreSchemas Server API using React Next.js
1. You need to download and install a copy of [Node.JS](https://nodejs.org/) on MacOS or Windows.  We would recommend you install the LTS (Long Term Support) version. 
2. We recommend you download and install [GitHub Desktop](https://desktop.github.com/) to checkout this repository. Read the [GitHub Desktop Documentation](https://docs.github.com/en/desktop).  You could also download a Zip of this repository.
3. You need to open a Command Window in Windows or Terminal for Mac. For Windows: Press Windows+R to open “Run” box. Type “cmd” and then click “OK” to open a regular Command Prompt. Mac: Open Finder, Go to Application, Utilities and Click on Terminals.
5. You will need to become familiar with using the [Command line](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Understanding_client-side_tools/Command_line) interface.  You need to go to the directory where **libreschemas-server-api-react** is installed (Git checkout) or unzipped. This involves typing `cd YourDirName` etc..
6. The first command you need to run in the **libreschemas-server-api-react** directory is:
`npm install`
This installs all the packages listed in the `package.json` file into `node_modules` (We are using Node.JS).  All these packages come from [NPM](https://www.npmjs.com).
7. Start a local dev server for the app with: `npm run dev`.  This will load the web server and it's location should be listed in the command window.  This is usually `https://localhost:3000`. If you open your browser at this location you should see the same as the instance of this running on https://api.libreschemas.org.
8. GraphQL is located at https://localhost:3000/api/graphql like it is live here: https://api.libreschemas.org/api/graphql.  Locally you can run test queries through https://studio.apollographql.com.
![apollographql landing page](https://www.libreschemas.org/images/apollographql_landing.png)
![apollographql studio](https://www.libreschemas.org/images/apollostudio.png)
9. Further examples of GraphQL queries can be found in `db/schema.js` in the comments at the bottom of the file.
10.  The **libreschemas-server-api-react** allows apps and websites to query it to provide data. In the next example we will demonstrate this with Postman and https://api.libreschemas.org. Download the [Postman](https://www.postman.com) App and install it on your PC or Mac.
11.  Create a new `HTTP request`.  Usually `File..New`. Then select `POST` from the dropdown. Add the request URL as `https://api.libreschemas.org/api/graphql`.  Select the `Body` tab and click `GraphQL`.  Add your query in the `Query` box. Then click `Send`.  The **libreschemas-server-api-react** should return the results of the query in JSON:
![postman](https://www.libreschemas.org/images/postman_example.png)
12. This should now give you a fundamental understanding of how LibreSchemas Client connects to the LibraSchema Server API.
13. If you open your **libreschemas-server-api-react** (the root directory) in a code editor like Microsoft Visual Studio Code you will find the LibreSchemas Server API code in `pages/api/graphql.js` and the `db` folder with more code. The `.env` file has the database details to connect to a read only instance of MongoDB with the LibreSchemas Datasets imported into it. MongoDB is Free and Open Source.  You can install your own MongoDB software on your computer or a server otherwise they offer free low use instances in the cloud.

## Encountering errors or functionality not working as expected
You will sometimes have to debug your app to find out why is it not working.  The [React Documentation](https://reactjs.org/docs/getting-started.html), [Next.JS Documentation](https://nextjs.org/docs/getting-started), [ApolloGraphQL](https://www.apollographql.com/docs/) and [GraphQL Documentation](https://graphql.org/learn/) are helpful in learning and fixing issues. The [MongoDB Documentation](https://docs.mongodb.com/) and [Mongoose Documentation](https://mongoosejs.com/) will be relevant for database setup and design.

Googling error messages can also show posts from helpful sites like [Stackoverflow](https://stackoverflow.com/) where others encounter similar problems to you. It can sometimes be trial and error but this is how you grow confidence and build experience. Taking regular breaks can be beneficial as well.

## Volunteers needed
LibreSchemas is maintained by volunteers and requires more volunteers to maintain this repository.  If you are interested in learning the skills above or are already proficient then please read [Contributing](https://www.libreschemas.org/contributing) and [Contact Us](https://www.libreschemas.org/contact-us) to get involved.