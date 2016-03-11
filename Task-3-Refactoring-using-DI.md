# Refactoring
For this task, you will be working with the task3 module (`<project-root>/task3`).

## Steps
We will:

* Wire up the project with Guice dependency injection
* Refactor our Step Definitions

## Glue all over
Perhaps you noticed in the previous task that the WorldGlue class had somewhat low cohesion? It's doing a lot, and over time, GodGlue-like classes become hard to maintain.

To combat this, we will reorganize the code from task2. It is already in the java directory.

In broad strokes we would like to:
* Separate Step Definitions related to the World from Step Definitions related to entity creation and modification. 
* Share whatever state we are building in our Scenarios between our Definition classes. 

Dependency injection is here to the rescue.

## Dependency injection (DI)
Cucumber has support for a [variety of dependency injection frameworks](https://cucumber.io/docs/reference/java-di#picocontainer). However, it is somewhat poorly documented, and since the [Guice implementation](https://github.com/cucumber/cucumber-jvm/tree/master/guice) has some, Guice is what we're using. The basic approach used in this task should be transferable to other frameworks, however.


### Maven dependencies
Add the following dependencies to the pom.xml of task3:

```xml
<dependency>
    <groupId>info.cukes</groupId>
    <artifactId>cucumber-guice</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>com.google.inject</groupId>
    <artifactId>guice</artifactId>
    <scope>test</scope>
</dependency>
```
### Boilerplate: Cucumber/Guice hookup
Some boilerplate is required to hook Cucumber up with Guice.

Add the following class to the task package:

```java
package task;

import com.google.inject.Binder;
import com.google.inject.Module;
import com.google.inject.Provides;

public class StateModule implements Module {
    @Override
    public void configure(Binder binder) {

    }
}
```
and this one

```java
package task;

import com.google.inject.Guice;
import com.google.inject.Injector;
import com.google.inject.Stage;
import cucumber.api.guice.CucumberModules;
import cucumber.runtime.java.guice.InjectorSource;

public class StepInjectorSource implements InjectorSource {
    @Override
    public Injector getInjector() {
        return Guice.createInjector(Stage.PRODUCTION, CucumberModules.SCENARIO, new StateModule());
    }
}
```

Create a file named `cucumber-guice.properties` directly under `task3/src/test/resources` (root of the classpath) with the following content:
```
guice.injector-source=task.StepInjectorSource
```

Cucumber will look for this file and use the StepInjectorSource class to create a Guice-injector which will be used for injecting our Step definition classes.

### Expanding the StateModule
Now we can finally start refactoring. We would like to get rid of the `@Before` method in WorldGlue, and instead inject a world instance into the class.

First, we create a world-provider method in the StateModule:
```java
@Provides
public World provideWorld() {
   return new World(
     headlessWorldBuilder().build()
   );
}
```

Then we modifiy the WorldGlue constructor like so:
```java
@Inject
public WorldGlue(World world) {
    this.world = world;
(...)
```

Finally, we delete the setup method annotated with `@Before`.

Before we can run our tests, we have to decide what scope we want our WorldGlue to use. Scope is described in detail under the [Cucumber guice documentation](http://cucumber.github.io/api/cucumber/jvm/javadoc/cucumber/api/guice/package-summary.html). We will be using scenario scope - so annotate WorldGlue with `@ScenarioScoped`. This makes sure that the step definition class is instantiated with fresh state for every Scenario. 

If everything is set up correctly, we should now be able to run `Task3Test` successfully. Do so by running the class from your IDE, or by using `mvn test -Dtest=Task3Test`

## Splitting up the code
Now it is time to refactor WorldGlue into at least one addtional class.

Create a new class very similar to WorldGlue called EntityGlue. It should be `@ScenarioScoped`, and have World injected in its constructor. Move everything which is related to entity creation and modification over to this class. 

When this is done the WorldGlue class might look something like this:
```java
@ScenarioScoped
public class WorldGlue {
    private World world;

    @Inject
    public WorldGlue(World world) {
        this.world = world;
    }

    @Given("^a delta of (.+)$")
    public void a_delta_of(float delta) {
        world.setDelta(delta);
    }

    @When("^the world has been processed$")
    public void the_world_has_been_processed() {
        world.process();
    }

    @When("^the world has been processed (\\d+) times$")
    public void world_processed_n_times(int n) {
        for (int i = 0; i < n; i++) {
            world.process();
        }
    }

    @Then("^the elapsed time system has accumulated (.+) seconds$")
    public void world_processed_n_times(double elapsedTime) {
        assertThat(world.getSystem(ElapsedTimeSystem.class).time())
                .isCloseTo(elapsedTime, withPercentage(0.00001f));
    }

    @Then("the entity count in the world is (\\d+)")
    public void entity_count_in_the_world(int count) {
        assertThat(
                world.getAspectSubscriptionManager().get(Aspect.all()).getEntities().size()
        )
                .as("entitycount in the world")
                .isEqualTo(count);
    }
}
```

Now that we have two scenario scoped classes, we have made our step definition classes a litte bit more cohesive. 
But what happens when we run the Task3Test now?

Boom! Test failure galore!

What happended? 

Well, by default, when Guice instantiates objects with dependencies created by provider methods, a new instance of the dependency is created every time. This means that two separate World instances are created, one for WorldGlue and one For EntityGlue. Changes done to the world in EntityGlue is not reflected in WorldGlue and vice versa. 

The fix is simple: we have to add the `@ScenarioScoped` annotation to the provideWorld() method in `StateModule`.
Do so now.

## Combining Glue and features in other packages
So far our .feature-files, test-classes and glue-classes has been residing within the same package. As a Cucumber StepDefinition library grows, it is useful to move things around in a more organized fashion.

We can control where a Cucumber powered JUnit-test looks for features and glue-code using `@CucumberOptions`.

Create a new package `task.external` and move the Task3Test there. 

If you try to run the test, no features will be found.

Instead of letting the test pick up glue and features from the package it resides in, we can want to point it to the correct location. 

Add the following to the `@CucumberOptions`-annotation of Task3Test:
```
glue = {"task"},
features = {"classpath:task"}
```

Here, `glue` tells Cucumber which package(s) to look for Glue-code in, and `features` tells cucumber where to look for .features. Both parameters supports the same kind of arguments that we used during task 2 using the CLI.

Run the Task3Test again, and verify that everything is executed successfully.

### Task 3 fin
That's it! Task 3 completed!

As with all refactoring, we could continue improving our Glue classes, but the above points should illustrate how we can use dependency injection, separate  glue-classes and package separation to improve the structure of Cucumber related code.