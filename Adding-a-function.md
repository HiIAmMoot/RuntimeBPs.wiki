## Adding a function ##
To add a new function, one needs to make a derived class of RuntimeBpObject. Take a look at ExampleNodes.h and ExampleNodes.cpp as a base for making a new function. Each funtion generally overrides the constructor and the Execute function. The constructor contains your general function info like name, category, description etc. Your input and output pins are defined here as well. In case you have a big list of functions you don't want to convert by hand, you can use the FunctionConverter python script to convert existing UE4 libraries and other classes like Actor.

Here's an example for a simple if statement.

```cpp
// .cpp

UBranch::UBranch()
{
	NodeName = "Branch";
	NodeCategory = "Flow Control";

	InputPins.SetNum(2);
	InputPins[0].MakeNodePin();// No args means execute

	InputPins[1].MakeNodePin("Condition", EVariableTypes::Bool);
	InputPins[1].Value.Array[0].SetBoolArg(true); // Default value

	OutputPins.SetNum(2);
	OutputPins[0].MakeNodePin("True");
	OutputPins[1].MakeNodePin("False");

}

void UBranch::Execute(int Index, int FromLoopIndex)
{
	if (GetConnectedPinValue(InputPins[1]).GetBoolArg())
	{
		Super::Execute(0, FromLoopIndex);// 0 here is the output pins array index
	}
	else
	{
		Super::Execute(1, FromLoopIndex);// 1 here is the output pins array index
	}
}
```

```cpp
// .h

UCLASS()
class RUNTIMEBLUEPRINTS_API UBranch : public URuntimeBpObject
{
	GENERATED_BODY()

public:

	UBranch();

	virtual void Execute(int Index, int FromLoopIndex = -1) override;

};
```