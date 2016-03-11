# Data Tables and custom types
For this task, navigate to the task4 module (`<project-root>/task4`).

## Steps
We will:

* Implement the missing steps of an existing feature
* Use Data Tables
* Use Java 8 streams to convert input
* Use a custom type converter

## Missing Step Definitions
We are going to create the Step Definitions required to make the `enemy-state.feature` execute successfully.

Run Task4Test in your IDE, or with`-mvn test -Dtest=Task4Test`. 

As usual Cucumber gives us a startingpoint, so copy paste the snippets in the output into the `EnemyGlue`-class. Tidy up by importing whatever classes are needed.

For two of the snippets, the inferred argument type is `DataTable`. Notice the comment about how we can use list of lists or lists of maps instead.

## Enum type conversion
First, lets implement "Given a world with a player who can interact with green enemies" step definition.

"green" should here be a parameter of type `com.cucumber.workshop.logic.enemy.Type`. Add this parameter and change "green" with a variable length capturing group (`(.+)` for instance). 

As implementaion code you can use this:

```java
Entity player = entityFactory().player(0, 0);
player.getComponent(InteractionType.class).type(type);
world.process();
```
(This creates a default player-entity in the world with postion 0,0 - and sets the interaction type of the player.)

Run the test and verify that this step is now running successfully.

## Data Table as List of Maps
Next lets implement "it contains enemies with the following state:"

Cucumber has inferred DataTable here, but we wont be using any of the DataTable-methods for this Step, so lets change the type to `List<Map<String, String>>` instead.

The list will contain one map per data-row in our feature-file for this step. The keys in the map is equal to the header row of the table in the feature.

Lets use a quick-and-dirty implementation to create the enemey state passed to the method: 

```java
public void it_contains_enemies_with_the_following_state(List<Map<String, String>> enemyValues) throws Throwable {
    enemyValues.stream().forEach(values -> {
        float x = Float.parseFloat(values.get("x"));
        float y = Float.parseFloat(values.get("y"));
        float radius = Float.parseFloat(values.get("radius"));
        int hitPoints = Integer.parseInt(values.get("Hit Points"));
        Type type = Type.valueOf(values.get("Enemy type").toUpperCase());

        Entity enemy = entityFactory().enemy(x, y);
        enemy.getComponent(Radius.class).r(radius);
        enemy.getComponent(HitPoints.class).hp(hitPoints);
        enemy.getComponent(Enemy.class).type(type);
    });
}
```

As you might imagine, this implementation will give very little help to people making "unsupported" changes to the feature-file, but it should do for now.

# Comparing test result with Data Tables
We have yet to implement our verification step. The Step Definition for "When the world should contain enemies with the following state:" is unimplemented.

First we need to retrieve the state which is relevant for our Step, from the World.

Our approach will be this:

1. Retrieve all entities in the world, which has both an Enemy and Position component.
2. Serialize position and enemy type for each entity into a map with keys matching the data-table headers
3. Put the maps in a list
4. Use `DataTable.unorderedDiff(List<?> other)` to verify serialized entity state with the expected state passed in as a Data Table.

So, for 1. you can use the following code snippet:

```java
EntitySubscription enemies = world.getAspectSubscriptionManager()
                                          .get(Aspect.all(
                                                  Enemy.class,
                                                  Position.class)
                                          );
```

The entity subscription can give us all entities matching the given aspect, at any point. The EntitySubscription api is somewhat clunky, as its meant for high performance iteration, so lets transform the subscription into a Java 8 stream with a little helper method:

```java
private Stream<Entity> streamSubscription(EntitySubscription subscription) {
    IntBag entities = subscription.getEntities();
    Stream.Builder<Entity> streamBuilder = Stream.builder();
    for (int i = 0; i < entities.size(); i++) {
        Entity entity = world.getEntity(entities.get(i));
        streamBuilder.add(entity);
    }
    return streamBuilder.build();
}
```

Calling `streamSubscription(enemies)` gives us a stream of type `Stream<Entity>`.

We now want to turn every entity into a map which contains the state our `Then` step needs. Lets make a small method we can use for mapping:

```java
private Map<String, String> enemyState(Entity e) {
    Map<String, String> values = new HashMap<>();
    Position pos = e.getComponent(Position.class);
    Enemy enemy = e.getComponent(Enemy.class);
    values.put("x", String.valueOf(pos.x));
    values.put("y", String.valueOf(pos.y));
    values.put("Enemy type", String.valueOf(enemy.type).toLowerCase());
    return values;
}
```

Use this method to map our entity stream: 

`streamSubscription(enemies).map(this::enemyState)` 

This us a stream of type `Stream<Map<String, String>>`, which is basically what we need!

Pull the stream down into a list by chaining on `.collect(Collectors.toList())`, and assign the stream.map.collect call to a variable:

```java
List<Map<String, String>> actualEntityState = streamSubscription(enemies)
        .map(this::enemyState)
        .collect(Collectors.toList());
```

THEN, finally, we can verify our expected result. Rename the method parameter from `arg1` to `expectedEntityState` or something similar. Then call:

```java
expectedEntityState.unorderedDiff(actualEntityState);
```

The `unorderedDiff` method verifies that our List<Map<String, String>> of actual state is equal to the expected entity state. The order of the rows in the tables are ignored. If we wanted order to count, we would use the `diff` method instead.

We should now have something that looks like this:

```java
@Then("^the world should contain (?:an enemy|enemies) with the following state:$")
    public void the_world_should_contain_enemies_with_the_following_state(
            DataTable expectedEntityState) throws Throwable {

        EntitySubscription enemies = world.getAspectSubscriptionManager()
                                          .get(Aspect.all(
                                                  Enemy.class,
                                                  Position.class)
                                          );

        List<Map<String, String>> actualEntityState = streamSubscription(enemies)
                .map(this::enemyState)
                .collect(Collectors.toList());

        expectedEntityState.unorderedDiff(actualEntityState);
    }

    private Stream<Entity> streamSubscription(EntitySubscription subscription) {
        IntBag entities = subscription.getEntities();
        Stream.Builder<Entity> streamBuilder = Stream.builder();
        for (int i = 0; i < entities.size(); i++) {
            Entity entity = world.getEntity(entities.get(i));
            streamBuilder.add(entity);
        }
        return streamBuilder.build();
    }

    private Map<String, String> enemyState(Entity e) {
        Map<String, String> values = new HashMap<>();
        Position pos = e.getComponent(Position.class);
        Enemy enemy = e.getComponent(Enemy.class);
        values.put("x", String.valueOf(pos.x));
        values.put("y", String.valueOf(pos.y));
        values.put("Enemy type", String.valueOf(enemy.type).toLowerCase());
        return values;
    }
```

Run Task4Test again, and verify that it now completes successfully.

Just so we can see the full benefit of the diff-methods, change any of the values in the `Then` table in `enemy-state.feature`, and rerunt the test. Take a look in the output for how the table-diff is formatted. It should be quite clear what the problem is.


# A final word on Data Tables
Data tables have some useful methods for comparison of data. However, it is up to you to make a flexible data table parser if you want to be able to pick-and-choose which columns should be included in a particular test.

In the `enemy-state.feature`, try removing the "radius" column from the first table, then run the test.

Did it blow up in our face? Yes, yes it did.

Try refactoring the implementation to support a varying amount of column. It might require some thought, so take your time.

# Custom types
Sometimes, especially if we create a lot of similar Step Definitions in the same domain, we might end up doing the same type of manual string-> type conversions. One way to reduce boilerplate is to use Cucumber Converters.

Lets refactor `the the_user_clicks_at` method, so it takes a Click type instead of x and y coordinates.

First, create this class:
```
public class Click {
    public final float x;
    public final float y;

    public Click(float x, float y) {
        this.x = x;
        this.y = y;
    }
}
```

Then change the parameters of the method from `int x, int y`  to `Click click`, Replace `@When("^the user clicks at (\\d+), (\\d+)$")` with `@When("^the user clicks at (.+)$")`. Fix up the implementation to use the field in the click class.

Run the test. 

Cucumber complains that it cannot convert the paramerter to the type Click. As usual, it gives a little clue about how to fix it. We need a ClickConverter, and we need to annotate our class with `@cucumber.deps.com.thoughtworks.xstream.annotations.XStreamConverter(ClickConverter.class)`.

Immediately this tells us that the flexibility of Custom types in Cucumber is less than sellar, as we have have to introduce a test dependency into our class. Its not a problem however, if we keep this type conversion to test-type classes.

Create a new calls called ClickConverter and let it implement `cucumber.deps.com.thoughtworks.xstream.converters.SingleValueConverter`. Create an implementation for the canConvert, toString and  fromString methods.

Remember, we want to convert 'Click'-classes, and we expect the format to be on the form 'x, y' without the ticks.

When you have completed the ClickConverter, annotate the CLick class with `@XStreamConverter(ClickConverter.class)`, then rerun the test. It should now pass.

#The End
And with that, you have finished all the tasks in this workshop! Congratulations! Now go out there and write some executable specifications!
