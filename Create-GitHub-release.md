This VSTS Build/Release task create GitHub release.

![task2](https://github.com/mikaelkrief/GitHub-Tools-vsts-extensions/blob/master/images/Screen2.1.png)

The parameters of the task are:
 - the GitHub connection
 - the repository
 - the tag value
 - the release name
 - the release note



## Yaml build
If you want  to use this task in Yaml Build, here the code of the step phase
```yml
 steps:
- task: DevMikaelKrief.githubtools.GitHubTag.GitHubTag@0
    inputs:
     githubEndpoint: "9279196d-7673-46dc-8e1e-3a59a53d79c7"
     repositoryName: "$(Build.Repository.Name)"
     tag: "v$(Build.BuildNumber)" 
     commmit: "$(Build.SourceVersion)"
```