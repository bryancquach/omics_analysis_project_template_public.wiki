# Overview

The directory structure of this template repo was designed to take advantage of some benefits of [modular](https://adacomputerscience.org/concepts/design_modular?examBoard=all&stage=gcse), [top-down](https://www.computerscience.gcse.guru/theory/top-down-design) design. As such, you will get more mileage from the repo by adapting a mindset of modularizing data, processes, and analyses. This page is intended to get you started on shifting into thinking about organizing your projects' data and analyses with modular design considerations.

Because academic research is often the umbrella under which omics analyses reside, a primary motivator for this repo and advocating for modular thinking is to improve the process of manuscript development and publication at various stages of the process:

* **Before drafting the manuscript:** Every scientist has ventured down an unfruitful analysis rabbit hole or have hit dead ends. With enough rabbit holes and backtracing from dead ends, it can be difficult to tease out the critical pieces across your analyses without a well-organized system for documenting processes and findings. Modular analysis design in conjunction with this repo simplifies the process of sifting through your work to find those critical pieces faster. 
* **While drafting the manuscript:** When multiple analysts contribute to a manuscript, a common scenario is for the writer to be heavily reliant on seeking out the person who did a particular analysis to get needed details (quality control criteria, model parameters, software names and versions, locations of results files, etc.). This repo structure helps mitigate that interpersonal dependency.
* **During peer review:** Addressing reviewer comments sometimes requires modifications to existing analyses. A modularized implementation of an analysis reduces the number of components in the analysis code base that need to be changed to incorporate the needed modifications.
* **After manuscript acceptance for publication:** Code sharing is sometimes required by journals. The template repo setup is designed to help simplify the process of sharing _reproducible_, quality code that produced the published results. The modular analysis design allows you to easily pull the specific iterations of components of your final analyses versions without having your "rabbit hole" code entangled with it.

---

# What is modularization?

Modularization has many definitions that vary depending on the domain and application (e.g., architecture vs. software development), but in simplest terms and for our purposes, modularization can be thought of as the division of an analysis into smaller sets of tasks. It is an approach to putting structure to complexity. Each task focuses on a specific part of the full analysis (e.g., data cleaning, sample QC, feature QC, statistical modeling, visualization). Partitioning into tasks provides the "building blocks" of an analysis that can be (somewhat) independently developed, tested/explored, and reused.

---

# When is modularization most relevant?

Modularization is not the solution for everything. There is an overhead cost (especially initially) in learning how to modularize projects that may not always be worth incurring depending on your project goals. For projects with small _and_ static teams, limited scope, short lifespan, and that have components with low probability of being reused or repurposed, the benefits of modularization become less appealing or irrelevant. Investment in modularization has a high short-term cost with longer-term benefits.

---

# Benefits of analysis modularization

Complexity itself is not inherently bad, but complexity without adequate organization leads to suboptimal outcomes due to reduced productivity, quality, and reproducibility. These are three characteristics important for modern, team-based scientific research. Modularizing your analyses can overcome common project management challenges and provide several benefits:

* **Better-designed analyses**: Modularizing an analysis requires you to identify all the component tasks needed to accomplish the analysis. This promotes more thoughtful analysis planning at the start, which helps to identify and address potential pain points early.
* **Scalability:** Many project tasks such as data retrieval and munging often serve as branching points for related but independent analyses. Modularizing prevents having to rewrite or duplicate code for the entire codebase every time you start a new type of analysis. It also enables you to localize the use of more costly computing resources to the more computationally demanding analysis tasks. This makes scaling simpler than with monolithic codebases.
* **Flexibility:** Modular analysis frameworks enable analysts to easily mix-and-match the specific iterations of different analysis tasks to produce many variations of the complete analysis workflow. This makes the exploratory and iterative nature of many scientific endeavors more manageable since improvements or changes can be explored for individual analysis tasks without affecting the entire system.
* **Easier debugging and maintenance:** Since analyses are decomposed into smaller tasks, debugging and troubleshooting can be done more systematically as opposed to searching through a monolithic codebase for errors. Updating a bug within an analysis task is also simpler since there is limited or no redundancy of code for an analysis task iteration. If multiple analyses had a common analysis task but a modular system was not used, then each of the analyses would have its own copy of the code for the common analysis task, increasing the maintenance burden and potential sources for errors.
* **Readability:** Smaller, well-defined analysis tasks are easier to comprehend than a large, monolithic codebase. Not having to understand the full codebase to work on a specific analysis task simplifies development.
* **Reproducibility:** Analysis tasks can be versioned independently (i.e., iterations are created at the task-level not for the full analysis). This allows for localized, easier management of changes. Reverting to a prior task iteration can be done without needing major refactoring of the whole codebase.
* **Reusability:** Some tasks within an analysis may be needed for another analysis. A modular codebase promotes reuse and mitigates duplicating the code when it is needed for a different analysis.
* **Task concurrency and division of labor:** Modularizing analyses enables teams to work on different tasks within the analysis in parallel since each task is either independent from others or a well-defined interface between tasks can be specified (i.e., clear standards for task input and output). This enables projects to more readily capitalize on the differing analysis expertise among analysts for addressing different types of tasks. Analysts familiar with modularized systems and their tech stack can jump on or off projects with relative ease without disrupting the whole codebase or progress for a project.


---

# Guidelines for analysis decomposition

Analysis decomposition is an art where the "best" way to partition an analysis into tasks is subjective and context specific. It often requires some trial-and-error to gain experience and intuition for what may be ideal for a given scenario. However, there are still some general guidelines that can be useful as you navigate this process.

## Use branch points as breakpoints

When mapping out the analyses for a project and identifying the analysis tasks in each of the analyses, you may notice that the initial parts of each analysis (or in a subset of analyses) are the same. For example, processing sample data for a specific dataset is a common early stage analysis task that might be needed across analyses. When you identify these commonalities, consider breaking the analyses into at least the common, initial component and the downstream independent components. Iterate this process if a subset of the downstream components share common tasks.

## Think bigger picture

We cannot see the future, but we can still try and anticipate the realm of analyses that may end up being part of a project. Consider these possibilities when deciding if an analysis task should be further divided in order to establish a branch point that may be shared for more analyses than just the ones you originally planned to do.

## Isolate tasks that are prime suspects for iteration

Some parts of analyses tend to get more "experimentation" than others. Sample quality control filtering comes to mind as a task where the metrics used and the thresholds set for sample exclusions can take on so many permutations. Another example is the plethora of software tools available to accomplish a particular statistical analysis like the regression model fitting for a genome-wide association study. Parts of analyses like these should be made into analysis tasks so that the many iterations/variations can be explored if needed without duplicating the other parts of your codebase.

## Tailor to technological constraints

This template repo is designed to be used with containerization technology (Docker) for easier reproducibility and portability. Because of this, building a container environment with all the software needed to run all the analyses for a project would be unwieldy due to the disk memory needs. Rebuilding the container if changes are needed would also be cumbersome. Containers for this repo are intended to be built for a specific analysis task or small subset of analysis tasks, so thinking about minimizing the size of your container environment can also help with deciding what should be considered an analysis task.

----

# Using modularization with the template repo

* Before embarking on an analysis, make a conceptual diagram of your analysis decomposition. Take advantage of organization tools like [Whimsical](https://whimsical.com/templates/simple-user-flow-diagram-template) to visualize the pieces of your analyses (i.e., tasks) and their relationships/dependencies. If this is your first venture into doing a particular type of analysis, use a toy dataset or a _small_ subset of your data to explore and identify the different analysis components.
* With your conceptual diagram as a guide, categorize your analysis tasks as data munging, exploratory analysis, or modeling/statistical inference. Within each of the subdirectories under `task/` in the repo, the first level of directory numeric IDs (e.g., `1_munging/0001`) is a distinct analysis task. Often times this is a process applied to a specific instance of a dataset. Any modifications to the process for the analysis task would then be given its own iteration, which is the second level of directory numeric IDs nested within the first level (`1_munging/0001/0001`, `1_munging/0001/0002`, etc.).
* Before implementing an analysis task, create a new repo branch. Ideally, _work done on an analysis task and iteration should be contained within a single repo branch until ready for a pull request_. Similarly, it is good practice for a repo branch to only be for one analysis task and iteration. If following this recommendation, then branches can be named using the convention `X_YYYY_ZZZZ`. Here `X` is the number prefix for `1_munging`, `2_eda`, or `3_modeling_and_inference`; `YYYY` is the analysis task level directory numeric ID; `ZZZZ` is the iteration level directory numeric ID. For example branch `2_0001_0005` would correspond to work being done in `task/2_eda/0001/0005`. This convention allows all analysts to easily see what directories are currently being actively developed to mitigate issues with two people accidentally using the same directory for different tasks or iterations.
* If a snippet of code is likely to be shared across analysis tasks or iterations of a task, consider building a generalized function or script for it in `src/`. This helps to reduce code redundancy.

----

Need more motivation for shifting to modular design thinking? Outside the context of this repo, it is an established framework that is [pervasive and beneficial in many areas](https://www.modularmanagement.com/blog/all-you-need-to-know-about-modularization)! 