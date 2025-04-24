In the **ksIotFrameworkLib**, a **component** is a core building block designed to provide modular and reusable functionality for IoT applications. Components are used to encapsulate specific features or behaviors, allowing developers to structure their applications in a clean and organized manner.

## Requirements

A component must derive from `ksf::ksComponent` and use `KSF_RTTI_DECLARATIONS` on top of class definition. This macro creates object identification functionality, implementing methods such as `::isA<Type>()` or `as<Type>()`.

```cpp
class ksMqttConnector : public ksComponent
{
	KSF_RTTI_DECLARATIONS(ksMqttConnector, ksComponent)
// ...

```