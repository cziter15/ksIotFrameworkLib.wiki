A **component** is a core building block designed to provide modular and reusable functionality for IoT applications. Components are used to encapsulate specific features or behaviors, allowing developers to structure their applications in a clean and organized manner.

## Important

A component must derive from `ksf::ksComponent` and use `KSF_RTTI_DECLARATIONS` on top of class definition. This macro creates object identification functionality, implementing methods such as `isA<Type>()` or `as<Type>()`.

```cpp
class ksMqttConnector : public ksComponent
{
	KSF_RTTI_DECLARATIONS(ksMqttConnector, ksComponent)
// ...

```

## Component States

A component has different states to help decouple logic execution and support two-stage initialization. Thanks to the `postInit()` method, you can find components that are already initialized and then safely call functions that depend on that state.

- **NotInitialized**  
  The component has not yet been initialized.

- **Initialized**  
  The component has been initialized. This state is reached after `init()` is called from the `NotInitialized` state.

- **Active**  
  The component is actively working. This state is entered after `postInit()` is called from the `Initialized` state.

- **ToRemove**  
  The component is marked to be removed during the next update cycle (removal order is dependent).
