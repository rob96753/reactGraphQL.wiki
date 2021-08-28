Welcome to the reactGraphQL wiki!


The db.js file can be used to pass authorization values to the application so you can access the GitHub API.
<code>
<syntaxhighlight lang="javascript">

    const github = {

    baseURL: "https://api.github.com/graphql",

    username: "<username>",

    headers: {

       "Content-Type": "application/json",

       Authorization: "<authorization key>"
      }

    }

    export default github;

</syntaxhighlight>
</code>
