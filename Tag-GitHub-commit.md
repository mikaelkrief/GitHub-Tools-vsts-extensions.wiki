This task create a Tag to commit that is GitHub repository.
The parameters of the task are:
 - the GitHub connection
 - the tag to create
 - the complet name of the repository (owner/repository)
 - the commit SHA id




If you want  to use this task in Yaml Build, here the code of the step phase

`queue: Hosted`

 `steps:`

`  - task: DevMikaelKrief.githubtools.GitHubTag.GitHubTag@0`

    `inputs:`
     `githubEndpoint: "9279196d-7673-46dc-8e1e-3a59a53d79c7"`
     `tag: "v$(Build.BuildNumber)"`
     `repositoryName: "$(Build.Repository.Name)"`
     `commmit: "$(Build.SourceVersion)"`
