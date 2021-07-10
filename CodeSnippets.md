### Code Snippets

#### Create blueprint in C++



```c++
const FString AssetPath = TEXT("Game/Artwork/MyAsset");

UClass* MyClassType = MyClass::StaticClass();
UPackage* MyPackage = CreatePackage(*AssetPath);

UClass* BlueprintClass = nullptr;
UClass* BlueprintGeneratedClass = nullptr;

IKismetCompilerInterface& KismetCompilerModule = FModuleManager::LoadModuleChecked<IKismetCompilerInterface>("KismetCompiler");
KismetCompilerModule.GetBlueprintTypesForClass(MyClassType, BlueprintClass, BlueprintGeneratedClass);

UBlueprint* MyBlueprint = FKismetEditorUtilities::CreateBlueprint(MyClassType, MyPackage, FName(TEXT("BlueprintName")), EBlueprintType::BPTYPE_Normal, BlueprintClass, BlueprintGeneratedClass);

FAssetRegistryModule::AssetCreated(MyBlueprint);

MyBlueprint->MarkPackageDirty();
MyPackage->SetDirtyFlag(true);
```

How I came this up: single-stepped how UE creates a blueprint using "create blueprint class".

