```json
{
  "Smart Selection Rules" : [
    {
      "notes" : "Julia Commits",
      "precision" : "normal",
      "regex" : "commit ([\\d\\w]{40})",
      "actions" : [
        {
          "title" : "open the commit",
          "action" : 1,
          "parameter" : "https:\/\/github.com\/JuliaLang\/julia\/commit\/\\1"
        }
      ]
    },
    {
      "notes" : "Julia Pull Requests",
      "precision" : "normal",
      "regex" : "Merge pull request #([\\d]{4,5})",
      "actions" : [
        {
          "title" : "open the pull request",
          "action" : 1,
          "parameter" : "https:\/\/github.com\/JuliaLang\/julia\/pull\/\\1"
        }
      ]
    },
    {
      "notes" : "Julia Issues",
      "precision" : "normal",
      "regex" : "(fix|fixes|Fix|Fixing|closes|Closes) #([\\d]{4,5})",
      "actions" : [
        {
          "title" : "open the issue",
          "action" : 1,
          "parameter" : "https:\/\/github.com\/JuliaLang\/julia\/issues\/\\2"
        }
      ]
    }
  ]
}
```