# Android

Para genera el build para android es necesario ejecutar el comando, en una consola dentro de la carpeta de nuestra aplicacion

> ionic cordova build --release android

Despues de esto se debe continuar con el proceso para publicar el app que consiste en:

Generar nuestra private key, con el comando en consola

> keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000

Firmar nuestra archivo apk, con el siguiente comando

> jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore HelloWorld-release-unsigned.apk alias_name

Para el cual es mas sencillo colocar la llave generada en el paso anterior, el .apk  en la misma carpeta

Por ultimo se debe realizar la optimisacion ejecutando el comando

> zipalign -v 4 HelloWorld-release-unsigned.apk HelloWorld.apk

Luego iniciaria el proceso de publicacion en Play Store


# iOS

Para este proceso es necesario:
* Contar con una computadora de la marca Apple.
* Estar inscrito y pagar el Apple Developer Program
* Conectar Xcode con nuestra cuenta de desarrollo de apple
* Crear los certificados para distribucion de la aplicacion
* Crear un identificador para la aplicacion

Para generar el build del app para produccion, ejecutar en la carpeta del proyecto el comando

 > ionic cordova build ios --release

Se debe crear la aplicacion iTunes connect con toda la informacion del app

Para subir el app se debe abrir el proyecto de xcode generado por ionic y crear el Archive de la aplicacion para posteriormente subirlo a App Store mediante Xcode.


Para informacion mas detallada ver [Documentacion oficial](https://ionicframework.com/docs/v1/guide/publishing.html)