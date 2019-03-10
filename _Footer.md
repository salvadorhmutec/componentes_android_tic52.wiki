La clase VideoView puede cargar imágenes de varias fuentes 
(como recursos o proveedores de contenido), se encarga de 
calcular su medición a partir del video para que se pueda usar en cualquier 
administrador de diseño, y brinda varias opciones de visualización
como escalado y tintado.
También tenga en cuenta que la identificación de la sesión de audio 
(desde getAudioSessionId()) puede cambiar de su valor 
devuelto previamente cuando se restaura VideoView.

Constructores publicos
VideoView(Context context)
VideoView(Context context, AttributeSet attrs)
VideoView(Context context, AttributeSet attrs, int defStyleAttr)
VideoView(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes)