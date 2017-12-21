This VSTS Build/Release task Tag GitHub commit.

![tasktag](https://github.com/mikaelkrief/GitHub-Tools-vsts-extensions/blob/master/images/Screen1.1.png)

### The parameters of the task are:
**[1] The GitHub connection:**

Choose or create a GitHub connection [(see here for details)](https://github.com/mikaelkrief/GitHub-Tools-vsts-extensions/wiki/GitHub-Service-End-point), if this task is added on build definition, you can use the same connection that the source build settings.

**[2] The repository:**

Select the GitHub repository, if this task is added on build definition, you can use the default value $(Build.Repository.Name)

**[3] The commit SHA id to tag:**

The Id of the commit, for tag the current commit that build, you can use the default value $(Build.SourceVersion)

**[4] The tag value:**

The tag of the commit with the current build number use $(Build.BuildNumber)



## Yaml build
If you want  to use this task in Yaml Build, here the code of the step phase
```yml
 steps:
- task: DevMikaelKrief.githubtools.GitHubTag.GitHubTag@0
    inputs:
     githubEndpoint: "9279196d-7673-46dc-8e1e-3a59a53d79c7"
     repositoryName: "$(Build.Repository.Name)"
     commmit: "$(Build.SourceVersion)"
     tag: "v$(Build.BuildNumber)" 
     
```