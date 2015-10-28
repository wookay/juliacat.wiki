```json
{
  "Smart Selection Rules" : [
    {
      "notes" : "Julia Commit",
      "precision" : "normal",
      "regex" : "commit ([\\d\\w]{40})",
      "actions" : [
        {
          "title" : "Julia Commit",
          "action" : 1,
          "parameter" : "https:\/\/github.com\/JuliaLang\/julia\/commit\/\\1"
        }
      ]
    },
    {
      "notes" : "Julia Merge pull request",
      "precision" : "normal",
      "regex" : "Merge pull request #([\\d]{4,5})",
      "actions" : [
        {
          "title" : "Julia Merge pull request",
          "action" : 1,
          "parameter" : "https:\/\/github.com\/JuliaLang\/julia\/pull\/\\1"
        }
      ]
    },
    {
      "notes" : "Julia Fix",
      "precision" : "normal",
      "regex" : "(fix|fixes|Fix|Fixing|closes|Closes) #([\\d]{4,5})",
      "actions" : [
        {
          "title" : "Julia Fix Issue",
          "action" : 1,
          "parameter" : "https:\/\/github.com\/JuliaLang\/julia\/issues\/\\2"
        }
      ]
    }
  ]
}
```