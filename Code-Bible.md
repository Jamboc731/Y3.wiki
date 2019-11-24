# Code Bible
## General Practices
```
Variable names = variableName;
    int = i_variableName;
    float = f_variableName;
    string = s_variableName;
    array = [type]A_variableName; (E.G. int array = iA_variableName;)
    multidimentsional array = [type]A[number of dimension]_variableName; (E.G. int[][] iA2_variableName;)
    Lists should always be initialised in their definition
    list = [type]L_variableName = new List<T>();  
Function names = FunctionName(_variableName);
Constant names = CONSTNAME
Class names = ClassName;
Enums = EVariableName
{
    statenameinlower
}
interface = IVariableName
{
    IFunctionName();
}
Specific class variable types may not need to follow naming conventions but others should:
        Vector3 V3_moveDirection;
        Rigidbody rb; // Using initials of the class
        Mobile mobile;
One word class names **do not** use single letters however use the entire word.
Variable should be split by type and if they are private, serialised, public or protected etc and should always have an access type also split into regions:
    #region Privates
    private float f_xInput;
    private string path;
    
    private Rigidbody rb;
    #endregion

    #region Serialized
    [SerializeField] private float f_moveSpeed;
    #endregion
```
## Code design:
```* Variable names explain WHAT you are doing, comments explain WHY you are doing it.
* No single letter variables (other than iterators.)
Docstrings are useful comment blocks that help further define your code and allow for granularity
///<summary>
///This is my dumb class to show off docstrings
///<param name="i_myInt">This interger is dumb but does stuff</param>
///<param name="s_myString">This string is dumb and also does stuff</param>
///</summary>
public class MyDumbClass : Monobehaviour
{
    int i_myInt;
    string s_myString;
    ///<summary>
    ///MyFunction increases i_myInt by _delta
    ///<param name="_delta">This interger is a modifier</param>
    ///</summary>
    private void MyFunction(int _i_delta)
    {
        i_myInt += _delta;
    }
}
```
## Derivation and Dependencies:
```
Every time you create a manager, derive from ManagerBase
```
## Bracing Style:
```
Function()
{
    for(int i = 0; i < i_myInt; i++)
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