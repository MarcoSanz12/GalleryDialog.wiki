# GalleryDialog ![spanish_flag](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/es.png)
[![Jitpack Link](https://jitpack.io/v/MarcoSanz12/GalleryDialog.svg)](https://jitpack.io/#MarcoSanz12/GalleryDialog)

GalleryDialog es una librería creada para permitir la visualización de **imágenes** y de **imágenes panorámicas 360**, de una forma cómoda y sencilla. Permiten añadir un texto explicativo de la foto en un footer que aparece y se oculta de forma dinámica.

*Actualmente solo funcionan con carga de imágenes mediante URL, utilizando [Glide](https://github.com/bumptech/glide), en un futuro me gustaría añadir la opción de pasarle drawables o bitmaps ya creados.*

Las imágenes normales utilizan la librería [TouchImageView](https://github.com/MikeOrtiz/TouchImageView), la cual permite hacer zoom mediante gestos.

Las imágenes 360 utilizan la librería [PanoramaGL](https://github.com/hannesa2/panoramaGL), la cual permite hacer zoom mediante gestos y activar rotación sensorial.

## Demostración
**GalleryDialog** ->

![GalleryDialog demo](https://github.com/MarcoSanz12/GalleryDialog/assets/100943352/6b38c636-e66d-4dc6-bf9c-d2cdfe0a0c2e)

**GalleryDialog360** ->

![GalleryDialog360 demo](https://github.com/MarcoSanz12/GalleryDialog/assets/100943352/87c7e389-6a03-4a55-a56d-134e85dc3167)

*(Ambas galerías tienen soporte para rotar la pantalla mediante el botón de rotación)*

## Como usar
Ambas clases son [DialogFragments](https://developer.android.com/guide/fragments/dialogs), contando con una función estática *newInstance()* para facilitar su creación.

Recomiendo crear una función extendida para mostrar el dialog al clickar en un ImageView.
```kotlin
// GalleryDialog
    private fun ImageView.setGalleryDialogOnClick(position: Int) = setOnClickListener {
        GalleryDialog.newInstance(
            images,
            position,
            GalleryDialogOptions(
                fileProviderAuthorities = "com.marcosanz.app",
                errorDrawable = R.drawable.ic_launcher_foreground,
                rotation = false
            )
        ).show(supportFragmentManager, "gallery_dialog")
    }
```

```kotlin
// Gallery360Dialog
private fun ImageView.setGallery360DialogOnClick(position: Int) = setOnClickListener {
        Gallery360Dialog.newInstance(
            images360[position],
            Gallery360DialogOptions(
                rotation = true,
                sensorialRotation = true
            )
        ).show(supportFragmentManager, "gallery_dialog")
    }
```

Mediante las clases DialogOptions se pueden personalizar algunos ajustes menores, como los textos que se muestran, permitir rotación o permitir rotación sensorial.

### Configuración adicional
- Para poder **compartir imágenes**, se tiene que declarar un [FileProvider](https://developer.android.com/reference/androidx/core/content/FileProvider) y pasar mediante el GalleryDialogOptions el FileProviderAuthorities.
- Si el Activity tiene configurado en el Manifest el campo *android:configChanges="layoutDirection"* la rotación de pantalla no funcionará correctamente.

En la aplicación de prueba se pueden ver estas funcionalidades en acción.

# Instalación
Añade el repositorio Jitpack a tu fichero build.gradle
```gradle
	dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://jitpack.io' }
		}
	}
 ```
Añade la dependencia en tu módulo
```gradle
dependencies {
	        implementation 'com.github.MarcoSanz12:GalleryDialog:{ ULTIMA_VERSIÓN }'
	}
 ```

# Licencia
GalleryDialog está disponible bajo licencia MIT. Lea el fichero [LICENSE.txt](LICENSE.txt) para más información.