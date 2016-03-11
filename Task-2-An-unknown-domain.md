# Existing Features

Navigate to the task `task2` module. It already contains some code and features:

* Javacode: `<project-root>/task2/src/test/java/task` 
* Resources: `<project-root>/task2/src/test/resources/task`

## Steps
In this task we will:
* Explore existing features
* Explore the CLI
* Group features by tagging them
* Create a new feature from preexisting Step Definitions

## The game domain
In this task, we will be looking at some existing specifications for simple game. Take a look at the resource-directory. It contains a number of `.feature`-files, each containing a piece of domain specification.

Run all the test with `mvn test`. There is quite a lot of output - how can we limit which tests we run?

### Cucumber commandline interface
The cucumber dependency comes bundles with the Cucumber Commandline Interface (CLI), and we can pass it arguments via the system parameter `cucumber.options` 

Run the following command:

`mvn test -Dcucumber.options="--help"`

The build should fail, but the build-output should contain a help-text with the available Cucumber options (as shown in the [Cucumber JVM documentation](https://cucumber.io/docs/reference/jvm#configuration)).

Lets utilize this, and run just `world.feature`:

`mvn test -Dcucumber.options="classpath:task/world.feature"`

We can even run just a single Scenario, if we know the linenumber is is at:

`mvn test -Dcucumber.options="classpath:task/entity_components.feature:15"`


To run a all feature in a directory on the classpath use:

`mvn test -Dcucumber.options="classpath:task"`

Using the CLI like this can be useful during development. But there is another way of controlling which features to run: Tags. 

#Tags
Tags are a way of grouping features and scenarios, and allows us to limit which specifications are run by a particular testclass. They are @-prefixed strings and you can place as many tags as you like above Feature, Scenario, Scenario Outline or Examples keywords. 

Modify the world.feature like so:
```
@world
Feature: The World
```

Create a new JUnit class by duplicating Task2Test, and name it WorldTest. In the new testclass, change the `@CucumberOptions` annotation by setting `tags = "@world"`. In Task2Test, set `tags="~@world"`.

Run WorldTest and Task2Test from your IDE or from maven using:

`mvn test -Dtest=WorldTest`

`mvn test -Dtest=Task2Test`

Which features are executed in each case?

Tags are inherited from parent elements. For example, if you place a tag above a Feature, all scenarios in that feature will get that tag. When a feature is run with pretty-print enabled, the tags in effect for each step is clearly shown.

You can also specify tags to the CLI like so:
`mvn test -Dcucumber.options="--tags @world"`


## Playtime
Explore the feature-suite further. Take especially notice of a couple of new keywords in use:

### Background
The `entity_component.feature` uses the keyword `Background:`. A background is a series of steps which is run prior to all Scenarios and Scenario Outlines in the Feature. It is useful when you Scenarios share a common setup.

### List arguments
The `iterating_systems.feature` uses a comma separated list to define entity components. Take a look at the Step definition of the method `an_entity_in_the_world` in the class `WorldGlue` to see how.

## Putting it all together
Its time for a little more challenge. Let us create new feature for an existing game-system, using the step definitions available in `WorldGlue`. It should be sufficient to borrow phrases from the existing features - without looking at the code.

### The task

The World has a velocity system. It can be described along the following lines:

> The velocity system should change the position of an entity every time the world is processed according to the following formula:

> new x-position = current x-position + x-velocity * delta

> new y-position = current y-position + y - velocity * delta  


**Action:** Create a Feature for the above specification

Keep in mind that you have to:
* Set the world delta
* Create an entity
* Add the components expected by the velocity system
* Process the world for changes to happen
* Assert the final position of the entity

It should not be necessary to create more glue code to accomplish this, but you might want to create a dedicated testclass so you can run just the new .feature file during development, or use the CLI features for that. 

Good luck!