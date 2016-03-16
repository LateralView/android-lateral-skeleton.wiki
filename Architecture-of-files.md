## String, dimen and style files

This files must be structured in groups of elements divided by their context. This means that in a first group or block we will add items of a specific activity or fragment, and then we will create another block for the next activities or fragments that we create.

As an example, here's a simple string file:

```xml
<!-- Home -->
<string name="home_drawer_open">Abierto</string>
<string name="home_drawer_close">Cerrado</string>
<string name="home_search_title">Buscar</string>
<string name="home_search_hint">¿Qué estás buscando?</string>
<string name="home_menu_clear_searchbar">Borrar</string>
<string name="home_menu_voice_recognition">Buscar por voz</string>
<string name="home_no_location_toast_message">No tienes una ubicación definida</string>

<!-- Sign In -->
<string name="sign_in_toolbar_title">Iniciar sesión</string>
<string name="sign_in_google_bt">Ingresar con Google</string>
<string name="sign_in_facebook_bt">Ingresar con Facebook</string>
<string name="sign_in_progress_dialog_title">Iniciando sesión</string>
<string name="sign_in_progress_dialog_text">Esto tomará solo unos segundos…</string>
<string name="sign_in_error_message">No pudimos registrarte, por favor intenta nuevamente.</string>
```

## Activities and fragments files

For these files we define the following order:

_Atributes_

* Static and final.
* Data structure. (e.g. ListView, ArrayList, HashMap, Array)
* UI variables following the order that they have in the layout. 
* Other.

_Methods_

* Constructor
* Lifecycle (e.g. onCreate(), onStart(), onResume())
* UI events (e.g. onClick())
* Public methods
* Protected methods
* Private methods
* Callbacks
* System events (e.g. onSaveInstanceState(), onBackPressed())

It's important to mention that on every case we have to respect the order public, protected, private.
