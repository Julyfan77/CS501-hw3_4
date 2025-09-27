
- **Top bar**: a blue `CenterAlignedTopAppBar` with white title text
- **Bottom navigation bar**: three items (Home, Settings, Profile)
- **FloatingActionButton**: shows a snackbar when clicked
- **Inner padding**: applied to keep content from overlapping with bars

## AI use

When using Material3's `CenterAlignedTopAppBar`, Android Studio shows a warning:

The fix is to add the annotation (by ChatGPT):

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
