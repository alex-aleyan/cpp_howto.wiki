  * How to :
    1. overload member functions
    1. overload operators
    1. write f-ions to support classes with dynamically allocated variables
  * Polymorphism/FunctionOverloading: writing two or more f-ions with the same name but different parameter list.
  * When to use FUNCTION OVERLOADING (multiple functions with the same name, but with different parameter lists):
    1. No reasonable default value exists.
    1. You need different algorithms
    1. Different types need to be supported in the parameter list.
  * IMPORTANT: Whenever you provide a class with a constructor that accepts arguments, you must provide a DEFAULT CONSTRUCTOR(paramereless consructor)!!!
			  Thus, the constructor that accepts no arguments but setup your object as required!!!
  * A CONSTRUCTOR consists of an INITIALIZATION STAGE and the BODY. When constructor is used to initialize an object's data, use the initializations stage of the constructor.
  * If a copy of a class object is to be made, it's a good idea to use the copy construct property: If this object contains pointers, than the copy of the pointers will be made
   and the new pointers will be pointing to the same member data as the original object. This leads to a disaster when either of the objects goes out of
   scope!!! Thus, as a rule of thumb do next:
    1. All member variables should be pointers to space allocated by the CONSTRUCT of that class.
    1. A MUST TO USE a COPY CONSTRUCT which will allocate new space for the new member variable pointers to point to!!!
	see the Cat example below and check the page 300 of the book
  * Overloading the Prefix Operator: returnType OPERATOR op () Ex: void operator++ () works kind of like a function but using the keyword operator
   followed by the operator to be replaced:
  * When overloading operators, remember:
    1. If the operator's return type is VOID, the operator can be applied onto an object (++i) but it CANNOT be assigned to an object (x = ++i). See Analysis on pg 305.
    1. The return value of an overloaded operator can be an object thus allowing us to assign its returned object to an other object (x = ++i). See Listing 10.10.
    1. Use THIS POINTER (pointer to the object of the class) to avoid creating temporary objects!!!!!!! THIS pointer can be used inside any kind of
	   proceedure implimenting method definitions of a particular class (ClassName::CONSTRUCT{...}; ClassName::DESTRUCT{...}; ClassName::SOME_METHOD{...}) See Listing 10.11
    1. The RETURN type of the OVERLOADING OPERATOR should be of type CONSTANT. This will prevent any operation performed on its returned object (++++i). See Listing 10.11
    1. When overloading BINARY OPERATORS, done the same way as postfix: ReturnType Class::OPERATORop (ParameterType & rhs){ return ReturnClass(this->value op rhs.value) }
	   but make sure that the construct initilizes the just created object of ReturnClass before it's being returned. SEE LISTING 10.14!!!!!!!!
    1. It's a good idea to provide the class with its own assignment operator. This way we can make sure that the pointers contained in the lhs object are not being set to point
	   to the same memory locations where the pointers of the rhs object are pointing to. Instead, we should write our own assignment operator to make sure that
	   the pointers of the lhs object get the values of the pointers of the rhs object. Example:

    ```
    Cat & Cat::operator= (const Cat & rhs)
      {
        if (this = &rhs) return *this; // if we are equating lhs object to itself, we don't need to take care of object pointers locations
        *itsAge = rhs.GetAge();
        *itsWeight = rhs.GetWeight();
      return *this // where this is the pointer to the lhs object so we just reassigning it to itself. 
      }
    ```