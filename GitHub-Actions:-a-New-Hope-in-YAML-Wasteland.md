The **main superpower** of a programmer is **her ability to automate almost everything.** That's where GitHub Actions shines... if you can write with confidence a **GitHub Workflow** in **YAML** to solve **your particular problem.** If you can't, there is still hope:

{% embed https://github.com/krzema12/github-actions-kotlin-dsl %}

## What does `github-actions-kotlin-dsl`?

`github-actions-kotlin-dsl`(\*) is a library that allow you to generate a GitHub Workflow for Kotlin Actions in a type-safe way.

<small>(*) I know that's quite a mouthful. I personally call it `github-actions.kts`</small>

**Demonstration:**

1) Go to a repository hosted on GitHub

2) Install Kotlin

```bash
alias apt-get=brew  # brew on macOS. Or whatever installer you use
apt-get install kotlin
```


3) Create a file `.github/workflows/hello_world_workflow.main.kts`

```kotlin
#!/usr/bin/env kotlin  
@file:DependsOn("it.krzeminski:github-actions-kotlin-dsl:0.21.0")  
  
import it.krzeminski.githubactions.actions.actions.CheckoutV3  
import it.krzeminski.githubactions.domain.RunnerType.UbuntuLatest  
import it.krzeminski.githubactions.domain.triggers.Push  
import it.krzeminski.githubactions.dsl.workflow  
import it.krzeminski.githubactions.yaml.writeToFile  
  
val workflow = workflow(  
    name = "Hello World Workflow",  
    on = listOf(Push()),  
    sourceFile = __FILE__.toPath(),  
) {  
    job(id = "test_job", runsOn = UbuntuLatest) {  
        uses(name = "Check out", action = CheckoutV3())  
        run(name = "Print greeting", command = "echo 'Hello world!'")  
    }  
}  
println("YAML Workflow: " + __FILE__.canonicalPath.replace(".main.kts", ".yaml"))  
workflow.writeToFile(addConsistencyCheck = false)
```

3) Make the file executable

`chmod +x .github/workflows/hello_world_workflow.main.kts`

4) Run the script

```basn
$ cd .github/workflows
$ ./hello_world_workflow.main.kts
YAML Workflow: .github/workflows/hello_world_workflow.yaml
```

The file `.github/workflows/hello_world_workflow.yaml` looks like this:

```yaml
# This file was generated using Kotlin DSL (.github/workflows/hello_world_workflow.main.kts).  
# If you want to modify the workflow, please change the Kotlin file and regenerate this YAML file.  
# Generated with https://github.com/krzema12/github-actions-kotlin-dsl  
  
name: Hello World Workflow  
  
on:  
  push:  
  
jobs:  
  "test_job":  
    runs-on: "ubuntu-latest"  
    steps:  
      - id: step-0  
        name: Check out  
        uses: actions/checkout@v3  
      - id: step-1  
        name: Print greeting  
        run: echo 'Hello world!'
```


Commit the two files and push on GitHub. A GitHub action should start.

At that point, you may ask yourself: **Wait but why 🤔 ?**

## GitHub Actions is a Wonderful  Service but

The **main superpower** of a programmer is **her ability to automate almost everything.**

Since that's precisely what GitHub Actions is here for, perfect right?

Unfortunately **most people can't write with confidence a GitHub workflow solving their particular problem**:  And that's because YAML is bad programming language - see below.

So instead we resort to **copy/paste programming**, trying to find someone that has already spent the time writing a workflow to solve a problem hopefully similar to ours.

Don't get me wrong, copy/paste programming is better than nothing, and I have written myself a guide to get a CI up and running in no time for Java/Kotlin developers

{% embed https://dev.to/jmfayard/how-do-i-setup-github-actions-for-my-gradle-or-android-project-3eal %}

But we are missing out if we can't automate our particular poblems.

So what's the issue?

## Github's YAML is a Bad Programming Language

<img width="667" alt="Screenshot 2022-07-08 at 16 47 03" src="https://user-images.githubusercontent.com/459464/178015819-c0c92baa-c813-43a5-8246-7ccff63399aa.png">
> Average YAML developer trying to get things done, loosing ten minutes or more between each iteration.


YAML in general is just a different way to write JSON, with a different set of issues.

But GitHub has extended YAML to something we should recognize as a programming language, according to the principle of [Duck Typing](https://en.wikipedia.org/wiki/Duck_typing).

**GitHub YAML:**
- allows to write arbitrary scripts
- that runs on abritrary VM on Azure
- with an arbitrary number of jobs and commands
- with a shitload of plugins written in a arbitrary language, that can be configured in all sort of ways
- with variables and secrets
- with for loops - a.k.a. strategy matrix
- with boolean logic - run this job only if the previous was successfull, run this action only on error
- with powerful GitHib expressions - a.k.a an `eval` function
- ...

The issue here is that 
- YAML was never designed for this
- Therefore support in your IDE is very poor
- You don't know YAML so you will waste time with the subtilities of its syntax

Most importantly:

> **The edit-compile-run feedback loop is super slow**

What you can't see in the picture above is that the GitHub Actions YAML developer might be wasting 10 minutes or more for each iteration of her script!

So is there a way out of the YAML wasteland?

## Type-Safe Workflows

```yaml
name: Hello: World!  
on:  
  pr:  
  schedule:  
   - cron: '7 42 * * 7'  
jobs:  
  "git checkout":  
    runs-on: "ubuntu latest"  
    steps:  
      - id: step-0  
        name: First: git checkout
        uses: actions/checkout@v3
```

Can you find the 7 errors in the workflow above?

Let's have a look at the Kotlin equivalent

```kotlin
val workflow = workflow(  
    name = "Hello: World",  // 1. error: semicolon not allowed
    on = listOf(  
        Schedule(listOf(
            // 2. named arguments 07:42 instead of 42:07 in the YAML
            // 3. error: Field 'dayWeek' outside of range 0..6
            Cron(minute = "42", hour = "7", dayWeek = "7"))
        ),  
        PR(), // 4. error: should be PullRequest() 
    ),  
    sourceFile = __FILE__.toPath(),  
) {
    job(
    id = "git checkout",  // 5. error: space not allowed in a job id
    runsOn = UbuntuLatest // 6. error: "ubuntu latest" was invalid
    ) {  
        // 7. error: semicolon not allowed here
        uses(name = "First: Check out", action = CheckoutV3())  
    }  
}
```

By just compiling and running the script we can prevent plenty of small errors **that would have wasted each 10 minutes of our time  on the CI.**

## Type-Safe Actions
Have a look a how this action is configured:

```yaml
steps:  
  - id: step-0  
    name: git check out  
    uses: actions/checkout@v3  
    with:  
      branch: main  
      fetch-depth: 0
```

There are two issues here: 
- `branch` looks like a valid parameter, but it isn't
- I have no idea what the magic value for `fetch-depth` means

Let see the Kotlin version:

<img width="687" alt="Screenshot 2022-07-08 at 16 00 32" src="https://user-images.githubusercontent.com/459464/178007767-ad7146af-bc54-448f-9894-c97d9169a737.png">

- Here we see clearly that `branch` is wrong, and auto-complete tells us to use `ref` instead
- `F1: Documentation`  allows us to see the documentation, and the special values have a name.

At the time I write those words, we have [89 supported action wrappers](https://krzema12.github.io/github-actions-kotlin-dsl/supported-actions/)

## Type-Safe Expressions

GitHub Actions also have a powerful syntax for expressions.

And I think you get it now: we havre a type-safe alternative for them:

![](https://user-images.githubusercontent.com/459464/176904326-4a7685cb-96d6-4ff2-a9b0-7a63f8bdb714.png)

![](https://user-images.githubusercontent.com/459464/176902143-454254d3-2bb7-4b93-91dd-64a589d980a8.png)


Read more at: https://krzema12.github.io/github-actions-kotlin-dsl/user-guide/type-safe-expressions/

## Migrate Automatically Your Existing Workflows

So now I can see what you are thinking: 

> This is pretty cool, and I wished I had that when I got started.
> But now I have YAML workflow that work, 
> and I don't want to restart from scratch.

I hear you.
I had the same concern.

And then a diabolic idea was born in my mind:

> Right so we can have a Kotlin script that writes som YAML
> But could we take the existing YAML and generate its Kotlin script?

As it turns out it's possible, and the **script-generator was born**

You run something like:

```bash
$ ./gradlew :script-generator:run --args /path/to/.github/workflows/build.yaml
Kotlin script written to build.main.kts Run it with: ./build.main.kts The resulting YAML file with be available at build.yaml
```

Once you have done that, you a semantic diff between the original YAML and the one produced by your new script with https://yamldiff.com/

I won't go in all the details: [read the friendly documentation](https://krzema12.github.io/github-actions-kotlin-dsl/user-guide/script-generator/)


## Behind the scenes: the Wrapper Generator

When I discovered the project, there were maybe a dozen of actions that were supported by the library. 

My main concern was: how do you scale up that?

There are dozens and dozens of actions. And they have new release adding or deprecating parameters all the time.

The answer: the maintainer Piotr Krzemiński and I introduced  **automatic code generation**:
- Take an action like `Vampile/setup-wsl@1`
- It has a file [actions.yml](https://github.com/krzema12/setup-wsl/blob/master/action.yml ) which contains all the inputs and outputs parameters along with their description
- The only thing missing is the type of each parameter. 
- We introduced a new file [action-types.yml](https://github.com/krzema12/github-actions-kotlin-dsl/blob/main/generated-action-types/README.md) that contains it
- From those two files, we generate a wrapper for this action the file [actions.vampire.VampireV1](https://github.com/krzema12/github-actions-kotlin-dsl/blob/3ce2026c8f40b00625f7400a1fc937a4200fbf34/library/src/gen/kotlin/it/krzeminski/githubactions/actions/vampire/SetupWslV1.kt#L15-L100) 
- This generation is done with [KotlinPoet](https://github.com/square/kotlinpoet), the script-generator from the previous paragraph as well.

Creating this wrapper generator was a lot of work but it is worth it:

At the time I write those words, we have [89 supported action wrappers](https://krzema12.github.io/github-actions-kotlin-dsl/supported-actions/)

## Behind the scenes: GitHub Actions

The other thing that allows us to scale up with our limited time to the challenge is: **GitHub Actions itself**.

We are the first users of our library, and leverage the power of GitHub Actions:

- to check whether some existing wrappers needs to be udpated (new parameter for example).
- to check wheter a new version is available for an existing wrapper (V2 to V3).
- to automate the release of our library.
- as the CI on our PRs

For the motivated, our actions are available at: https://github.com/krzema12/github-actions-kotlin-dsl/tree/main/.github/workflows

This really hits home for me: what a superb asset GitHub Actions can be if you can feel confident that you can write a workflow to solve your particular problem with confidence.

## FAQ

### What if I Don't Know Kotlin?

I don't think the choice of programming language matters. Only that it is a modern programming language with good IDE support.

We are doing only basic stuff here. We build a `Workflow` object by calling `workflow()` then `job`  then `run("my command")` or `uses("step name", MyActionWithParameters(....)`

The only thing is that you need to install [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download) but it's free and awesome.

### Any drawbacks?

IntelliJ does not support Kotlin Scripts as well it does normal Kotlin programming.  Hopefully this gets better with time.

Compiling and running a Kotlin script is slower than you are used to with a TypeScript/Python script. But that's still two order of magnitude better than having to commit, push and wait 10 minutes on the CI.

If you use it in a team, make sure that your colleague undertand that the YAML file was generated. Like indicated at the top by `# This file was generated using Kotlin DSL (.github/workflows/hello_world_workflow.main.kts).`

You are welcome to send them a link to my article :)



## Links
- GitHub: https://github.com/krzema12/github-actions-kotlin-dsl
- Documentation: https://krzema12.github.io/github-actions-kotlin-dsl/

That's all I have friends. Thanks a lot of you made is this far. I would love to hear from your feedback if you give it a try.