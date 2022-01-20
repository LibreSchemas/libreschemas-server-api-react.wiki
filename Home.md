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
9. A further few example GraphQL queries can be found in `db/schema.js` in the comments at the bottom of the file.
