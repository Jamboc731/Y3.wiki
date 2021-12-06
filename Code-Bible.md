# Code Bible
## General Practices
```
Function names = FunctionName(_variableName);
Constant names = CONSTNAME
Class names = ClassName;

enum EVariableName
{
    stateName
}

interface IVariableName
{
    IFunctionName();
}

Variable names = variableName;
    int = i_variableName;
    float = f_variableName;
    string = s_variableName;
    array = [type]A_variableName; (E.G. int array = iA_variableName;)
    Dictionary = D_variableName
    Lists should always be initialised in their definition
    list = [type]L_variableName = new List<T>();
    ClassName cn_newClass;
    IInterface Ii_interface;
    EEnum Ee_enum;

Specific class variable types may not need to follow naming conventions but others should:
        Vector3 v_moveDirection;
        Rigidbody rb; // Using initials of the class
        Mobile mobile;

One word class names **do not** use single letters however use the entire word.

Group similar variable by functionality using headers or comments
    // Input settings
    private float f_xInput;
    private string path;
    // References
    private Rigidbody rb;
    private Animator anim;

    [Header("Movement vars")]
    [SerializeField, Tooltip("If required")]
    private float f_moveSpeed;
    
```
## Code design:
```* Variable names explain WHAT you are doing, comments explain WHY you are doing it.
* No single letter variables (other than iterators.)
Docstrings are useful comment blocks that help further define your code and allow for granularity
///<summary>
///This is my dumb class to show off docstrings
///</summary>
public class MyDumbClass : Monobehaviour
{
    ///<summary>This interger is dumb but does stuff</summary>
    int i_myInt;
    ///<summary"s_myString">This string is dumb and also does stuff</summary>
    string s_myString;
    ///<summary>
    ///MyFunction increases i_myInt by _delta
    ///</summary>
    ///<param name="_delta">This interger is a modifier</param>
    private void MyFunction(int _delta)
    {
        i_myInt += _delta;
    }
}
```
## Derivation and Dependencies:
```
ControllerBase that any other controllers inherit from to allow for hot swapping to AI controllers
Base object prefabs that implement unique objects.
Every time you create a manager, derive from ManagerBase
```
## Bracing Style:
```
Function()
{
    foreach(var _v_value in whatever)
    {

    }
    for(int i = 0; i < _i_myInt; i++)
    {
        if(s_myString != null)
        {
            switch(i_myInt)
            {
                case 1:
                    break;
                case 2:
                    break;
            }
        }
        else i_myInt = 1; // One lined if/else statements are fine
    }
}
```