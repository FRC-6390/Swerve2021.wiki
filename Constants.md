# How our constants work
Our constants work a bit differently than from other teams, we use interfaces instead of a static class, and we put enumerators (enums) in our constants
### Rules of the constants file
1. Every variable is in all caps `myConstant` <-Wrong `MY_CONSTANT` <-Correct
2. Only constants go into... constants, no variable that changes ever will be allowed in constants
3. The name of the constant should be self-explanatory `THE_CONSTANT_FOR_THAT_SWERVE_THING` <-Wrong `SWERVE_DRIVE_GEAR_RATIO` <-Correct

## How to add a variable to constants
before adding a variable make sure that, the variable doesn't already exist somewhere in the constants file, and make sure the variable you are adding doesn't change. Once you've confirmed that the variable doesn't already exist the first thing you need to do is to check the enumerators (enum) that we have if you think that the variable you are trying to add will fit in one of the already existing enums please add it there. To add it to an enumerator please do the following,
1. remove the ; from the last constants ex: `WHEEL_RADIUS(0.0508),MAX_SPEED(3.0),MAX_ANGULAR_SPEED(3.145),MAX_ANGULAR_ACCELERATION(6.29); <--Remove`
2. add a , in the spot where the ; was just at ex: `WHEEL_RADIUS(0.0508),MAX_SPEED(3.0),MAX_ANGULAR_SPEED(3.145),MAX_ANGULAR_ACCELERATION(6.29),`
3. add the name of your variable (In all caps) ex: `WHEEL_RADIUS(0.0508),MAX_SPEED(3.0),MAX_ANGULAR_SPEED(3.145),MAX_ANGULAR_ACCELERATION(6.29),NEW_CONSTANT();`
4. in the brackets add the value of the variable ex: `WHEEL_RADIUS(0.0508),MAX_SPEED(3.0),MAX_ANGULAR_SPEED(3.145),MAX_ANGULAR_ACCELERATION(6.29),NEW_CONSTANT(1);`

if the variable you added is cause errors it's most likely because the enum was not made to handle that variable type, to make the enum be able to handle your variable type follow these steps

1. add this inside the enum ex: `private putEnumNameHere(){}`
2. add the variable type you are adding ex: `private double myDouble;
private putEnumNameHere(){}` (private **double** changes to the variable type you are dealing with)
3. add the parameters ex: `private double myDouble;
private putEnumNameHere(double myDouble){}`
4. make the variable equal to the parameter variable ex:
`private double myDouble;
private putEnumNameHere(double myDouble){
this.myDouble = myDouble;}`
5. add a get method inside the enum ex: `public double getDouble(){
            return myDouble;
        }` (make sure the **double** is changed to the variable you are using)

If the variable you are adding doesn't fit inside an existing enumerator just add it inside the interface as if you were adding a normal variable
### Why interfaces?
we use interfaces because to our knowledge an interface is more efficient than a static class, an interface also automatically adds `public static final` to each variable that is in it.
### Why Enumerators?
We use enumerators with an interface because of how much easier it makes to be able to read the code and know where to put stuff, an enumerator allows us to neatly organize everything into their own spots and just make it overall easier to use and read