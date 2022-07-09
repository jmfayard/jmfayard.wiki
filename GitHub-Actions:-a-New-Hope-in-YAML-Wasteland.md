The **main superpower** of a programmer is **her ability to automate almost everything.** That's where GitHub Actions shines... **if** you can write with confidence a **GitHub Workflow** in **YAML** to solve **your particular problem.** That's a big **if**. But if you can't, there is still **hope**.

{% embed https://github.com/krzema12/github-actions-kotlin-dsl %}

## What does `github-actions-kotlin-dsl`?
<img width="1440" alt="what-is-github-action kts" src="https://user-images.githubusercontent.com/459464/178108255-ce787d5c-75b7-417a-86f5-0a6ff5aad55a.png">
`github-actions-kotlin-dsl`(\*) is a library that allow you to generate a GitHub Workflow for Kotlin Actions in a type-safe way.

<small>(*) I know that's quite a mouthful. I personally call it `github-actions.kts`</small>

1) Edit the script in IntelliJ IDEA Community Edition which is free and awesome
2) Put the script in the folder `.github/workflows`, make it executable
3) Install Kotlin for example with `apt-get install kotlin`  to be able to compile and run the script
4) `github-actions-kotlin-dsl` is the library you use to build a GitHub Workflow object
5) At the end you call `workflow.writeToFile()` 
6) which generates `.github/workflows/$NAME$.yaml`  which you can then run on GitHub Actions.

You can see underlined in blue that the main components of a YAML workflow have a striaghtforward Kotlin equivalent: `workflow() Push() job() uses() run() GithubActionNameVxxx()`

To actually run your first Kotlin Workflow, [read the friendly documentation](https://krzema12.github.io/github-actions-kotlin-dsl/user-guide/getting_started/)

At that point, you may ask yourself:

> **Wait but why 🤔 ?**

## GitHub Actions is a Wonderful  Service But...

![image](https://user-images.githubusercontent.com/459464/178108668-46863515-00e6-4420-ad6e-30b0d0ffb455.png)


The **main superpower** of a programmer is **her ability to automate almost everything.**

Since that's precisely what GitHub Actions is for, all good right?

Unfortunately **most people can't write with confidence a GitHub workflow solving their particular problem**:  And that's because YAML is bad programming language - see below.

So instead we resort to **copy/paste programming**, trying to find someone that has already spent the time writing a workflow to solve a problem hopefully similar to ours.

Don't get me wrong, copy/paste programming is better than nothing, and I have written myself a guide to get a CI up and running in no time for Java/Kotlin developers

{% embed https://dev.to/jmfayard/how-do-i-setup-github-actions-for-my-gradle-or-android-project-3eal %}

But we are missing out if we can't automate our particular problems.

So what's the issue?

## Github's YAML is a Bad Programming Language

<img width="667" alt="Screenshot 2022-07-08 at 16 47 03" src="https://user-images.githubusercontent.com/459464/178015819-c0c92baa-c813-43a5-8246-7ccff63399aa.png">


> Average YAML developer trying to get things done, loosing ten minutes or more between each iteration.


YAML in general is just a different way to write JSON.

*With a different set of issues...*

But GitHub has extended YAML to something we should recognize as a programming language, according to the principle of [Duck Typing](https://en.wikipedia.org/wiki/Duck_typing).

**🐥 GitHub YAML as a programming language: 🐥 **

- it allows to write arbitrary scripts
- it runs on abritrary VM on Azure
- ...with an arbitrary number of jobs and commands
- ...with a shitload of plugins written in a arbitrary language, and which can be configured in all sort of ways
- ...with variables and secrets
- ...with for loops - a.k.a. strategy matrix
- ...with boolean logic - run this job only if the previous was successfull, run this action only on error
- ...with powerful GitHib expressions - a.k.a an `eval` function
- ...

If it walks like a duck and it quacks like a duck, then it must be a duck.

> The issue here is that YAML was never designed for this

Therefore support in your IDE is very poor. Also you don't know YAML well, so you will waste time messing with its syntax.

Most importantly:

> **GitHub Action's edit-compile-run feedback loop is super slow**

What you can't see in the picture above is that the GitHub Actions YAML developer might be wasting 10 minutes or more for each iteration of her script!

So is there a way out of the YAML wasteland?

## Type-Safe Workflows

In YAML, an incorrect syntax looks very much like a correct one.

```
on:
  cron: '7 42 * * 7'
  schedule: '7 42 * * 7'  
  cron:
    schedule: '7 42 * * 7'
  schedule:
    cron:  '7 42 * * 7'    
  schedule:  
   - cron: '7 42 * * 7'
```

Which syntax is the correct one?

<img width="436" alt="Screenshot 2022-07-09 at 16 01 56" src="https://user-images.githubusercontent.com/459464/178109081-049c54b1-db89-4658-8669-266460f2caae.png">

This time there is no debate. The simple existence of a type system makes all sort of tiny mistakes disappear!

The library also guarantees that whatever content it produces is valid YAML
... good luck with that if you edit the YAML manually.

In addition there are runtime checks that will fail on you now and quickly, instead of failing slowly and later.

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
    name = "Hello: World",  // 1. runtime error: semicolon not allowed
    on = listOf(  
        Schedule(listOf(
            // 2. named arguments 07:42 instead of 42:07 in the YAML
            // 3. runtime error: Field 'dayWeek' outside of range 0..6
            Cron(minute = "42", hour = "7", dayWeek = "7"))
        ),  
        PR(), // 4. compile error: should be PullRequest() 
    ),  
    sourceFile = __FILE__.toPath(),  
) {
    job(
    id = "git checkout",  // 5. runtime error: space not allowed in a job id
    runsOn = UbuntuLatest // 6. compile error: "ubuntu latest" was invalid
    ) {  
        // 7. runtime error: semicolon not allowed here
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

Let's see the Kotlin version:

<img width="687" alt="Screenshot 2022-07-08 at 16 00 32" src="https://user-images.githubusercontent.com/459464/178007767-ad7146af-bc54-448f-9894-c97d9169a737.png">

- Here we see clearly that `branch` is wrong, and auto-complete tells us to use `ref` instead
- `F1: Documentation`  allows us to see the documentation, and the special values have a name.

At the time I write those words, we have [89 supported action wrappers](https://krzema12.github.io/github-actions-kotlin-dsl/supported-actions/)

## Type-Safe Expressions

GitHub Actions also have a powerful syntax for expressions.

And I think you get it now: we havre a type-safe alternative for them too:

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

> Right so we can have a Kotlin script that writes some YAML
> But could we take the existing YAML and generate its Kotlin script like a child would give birth to its parent?

As it turns out it's possible, and after some intense hacking, the **script-generator was born**

You run something like:

```bash
$ ./gradlew :script-generator:run --args /path/to/.github/workflows/build.yaml
Kotlin script written to build.main.kts 
Run it with: ./build.main.kts 
The resulting YAML file with be available at build.yaml
```

Once you have done that, you a semantic diff between the original YAML and the one produced by your new script with https://yamldiff.com/

I won't go in all the details: [read the friendly documentation](https://krzema12.github.io/github-actions-kotlin-dsl/user-guide/script-generator/)


## Behind the scenes: the Wrapper Generator

When I discovered the project, there were maybe a dozen of actions that were supported by the library. 

My main concern was: how do you scale that up?

There are dozens and dozens of GitHub Actions. And they have new release adding or deprecating parameters all the time.

The answer: the maintainer Piotr Krzemiński and I introduced  **automatic code generation**

- The wrapper generator... takes an action like [`Vampire/setup-wsl@1`](https://github.com/Vampire/setup-wsl)
- It downloads its [action.yml](https://github.com/krzema12/setup-wsl/blob/master/action.yml ) file (required by GitHub), which contains all the inputs and outputs parameters along with their description
- The only thing missing is the type of each parameter. 
- We introduced a new file [action-types.yml](https://github.com/krzema12/github-actions-kotlin-dsl/blob/main/generated-action-types/README.md) that contains them
- From those two files, we generate a wrapper for this action the file [actions.vampire.VampireV1](https://github.com/krzema12/github-actions-kotlin-dsl/blob/3ce2026c8f40b00625f7400a1fc937a4200fbf34/library/src/gen/kotlin/it/krzeminski/githubactions/actions/vampire/SetupWslV1.kt#L15-L100) 
- This generation is done with the [KotlinPoet](https://github.com/square/kotlinpoet) library. That's also what powers the script-generator from the previous paragraph.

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

This really hits home for me: what a superb asset GitHub Actions can be if you can feel confident that you can write a workflow to solve your particular problem.

## FAQ

### What if I Don't Know Kotlin?

I don't think the choice of programming language matters, as long that it's not Bash. I mean that any modern programming language with good IDE support would be up to the task.

We are doing only basic stuff here. We build a `Workflow` object by calling `workflow()` then `job`  then `run("my command")` or `uses(MyActionWithParameters(....))`

The only thing is that you need to install [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download) but it's free and awesome.

### Any drawbacks?

The YAML and the Kotlin will get out of sync if you don't run the Kotlin script before committing it, if you forget to commit the YAML file, or if you edit the YAML file directly. We have a consistency check to fail early when that's the case. Just use `workflow.writeToFile(addConsistencyCheck = true)`. The trade-off is that the CI will be something like 15s slower.

IntelliJ does not support Kotlin Scripts as well it does normal Kotlin programming.  Hopefully this gets better with time.

Compiling and running a Kotlin script is slower than you are used to with an interpreted language like Python or JavaScript. But it's still two orders of magnitude faster than having to commit, push and wait 10 minutes on the CI.

If you use it in a team, you have to make sure that your colleagues undertand that the YAML file was generated by the Kotlin script. Mind you the first YAML line tells it: `# This file was generated using Kotlin DSL (.github/workflows/hello_world_workflow.main.kts).`

You are welcome to send them a link to my article :)



## Links
- GitHub: https://github.com/krzema12/github-actions-kotlin-dsl
- Documentation: https://krzema12.github.io/github-actions-kotlin-dsl/

The title for this article was stolen from Michel's Pardo talk [Kotlin: a new Hope in Java 6 Wasteland](https://academy.realm.io/posts/droidcon-michael-pardo-kotlin/) which made want to switch to Kotlin back in the days.

## The End 🔚
That's all I have friends. Thanks a lot of you made is this far. 

I'm especially happy to be back writing articles, something I didn't manage to do since almost one year.

I would love to hear from your feedback if you give it a try.