# Implement a new model

This section explains how to implement a new model.
For a basic source example have a look into the [dummy-model](https://hansolo.naymspace.de/gitlab/ogumi/dummy-model/tree/master).
It is very basic and just an example that does not calculate anything reasonable.

## Basic Setup

Create a new Java Maven Project. Add the Ogumi model library as dependency in your `pom.xml`:

```
<dependency>
  <groupId>com.naymspace.ogumi</groupId>
  <artifactId>ogumi-model</artifactId>
  <version>1.2-SNAPSHOT</version>
  <type>jar</type>
</dependency>
```
**Please make sure you added the artefact server `https://artefacts.naymspace.de/repository`**

```
<distributionManagement>
        <repository>
          <id>naymspace-snapshots</id>
          <name>naymspace-snapshots</name>
          <url>https://artefacts.naymspace.de/repository/snapshots</url>
        </repository>
    </distributionManagement>
```

**or use the library that is contained in the server repository in the `/libs` directory**

## Extending the `AbstractModel`

Now you can start implementing a new model. Create a class for your model, it should extend
the `AbstractModel` from the Ogumi model library
(full name is `com.naymspace.ogumi.model.AbstractModel`).
**Plase make sure that the class name is unique.**

### Constructor

Start by implementing the constuctor. Some variables must be defined here, a minimal
constructor looks like this:

```
public MyModel() {
  super();
  super.parseAnnotations();
  integrator = new DormandPrince853Integrator(1.0e-8, 1.3, 1.0e-14, 1.0e-10);
  t_0        = 0.0;
  t_step     = 1.0;
  t_max      = 201.0;
  y_0        = new double[] { 0.0, 0.0};
  yNames     = new String[] {"out1", "out2"};
}
```

At first the super constructor is called to initialize everything inherited properly.
The function `parseAnnotations` parses the annotations you add later to define e.g.
admin input values (see section Annotations).
As you can see you must define an `integrator`. You can choose an integrator
from [Apache Commons Math](http://commons.apache.org/proper/commons-math/),
solving first order differential equations, see
[Ordinary Differential Equations Integration](http://commons.apache.org/proper/commons-math/userguide/ode.html).
Now you set default values for the time and start vector. Some of them can be overwritten later by the settings
in the admin interface (`t_step` and `t_max`).

 - `t_0`: initial start time
 - `t_step`: the time step you want to use
 - `t_max`: end time
 - `y_0`: start vector
 - `yNames`: The names of the graphs for the resulting values

### Annotations

With annotations you define the variables players and admins can set.
Add class fields for each variable the players or admins can edit. Annotate them
using `@UserInput` or `@AdminInput`. Those annotations accept parameters to define
the appearance of the input fields in the app or the admin interface:

 - `name`: the name of this input
 - `min`: the minimum value that can be set by the player
 - `max`: the maximum value that can be set by the player
 - `displayAs`: the type of the field, either "slider" or "inputfield"

An example Annotation to define a user input field named "effort"
where the user can choose values between `0.00` and `10.00`:

```
public class MyModel extends AbstractModel {
...

  @UserInput(name="effort", min=0.0, max=10.0)
  double e = 0.0;

...
}
```

Add the annotation `OutputField` to mark output fields that can be shown or
hidden and can be used as profit for the experiment. You must set the parameter
`name` here.

### Methods

Now you should implement all abstract methods (as suggested by your IDE).
Have a look into the `Model` interface (javadoc) for explanations of the methods you
have to implement.

The method `calculateUserInput` can calculate e.g the sum of all players
inputs to use them as variable in the model calculation. 
Inside `initUserInput` you should initialize the input of the players.
The function `getDimension` returns the dimension of the resulting array of you model
calculation.
The model calculation itself is done in `computeDerivatives`. This is the most
important method of your model.

If you wish to see more result graphs, then you can override the function named
`calculateOutput`:
```
  @Override
  public ModelOutput calculateOutput(Double t){
    ModelOutput out = super.calculateOutput(t);
    out.addOther("myGraph", myFun(out.getYs(), ...));
    out.addCumulated("myValue", myValue);
    return out;
  }
```

# Compiling the model

When compiling the model to create a JAR file, make sure that the `ogumi-model` is not inserted.
The server did load the dependency and does not need the classes for each uploaded model. Your JAR will be smaller and the example class inside the lib causes class loader problems.