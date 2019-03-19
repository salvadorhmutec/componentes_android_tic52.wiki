Los *RadioButton* permite al usuario seleccionar una opción de un conjunto. Se deben usar para conjuntos opcionales que son mutuamente excluyentes y si se cree que el usuario necesita ver las opciones disponibles de lado a lado.
Si no, se puede usar un spinner en su lugar.
![Ejemplo](https://developer.android.com/images/ui/radiobuttons.png)

Para crear cada botón de opción, es necesario crear un *RadioButton* en el layout. Sin embargo, dado que los botones de opción son mutuamente exclusivos, se deben agrupar en *RadioGroups*. Al agruparlos, el sistema garantiza que solo se pueda seleccionar una opción a la vez.

Las clases clave son las siguientes:
- *RadioButton*
- *RadioGroup*

### Eventos onClick
Cuando el usuario selecciona uno de los botones de radio, el objeto correspondiente al RadioButton recibe un evento onClick.

Para definir los eventos, es necesario agregar el atributo `android:onClick` al elemento `<RadioButton>` en el diseño XML. El valor de este atributo debe ser el nombre del método que se desea llamar en respuesta a un evento. 

Por ejemplo, aquí hay un par de objetos *RadioButton*:

```xml
<?xml version="1.0" encoding="utf-8"?>
<RadioGroup xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">
    <RadioButton android:id="@+id/radio_pirates"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/pirates"
        android:onClick="onRadioButtonClicked"/>
    <RadioButton android:id="@+id/radio_ninjas"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/ninjas"
        android:onClick="onRadioButtonClicked"/>
</RadioGroup>
```

Dentro del *Activity* que alberga este diseño, el siguiente método controla el evento de ambos RadioButton.

```java
public void onRadioButtonClicked(View view) {
    // Is the button now checked?
    boolean checked = ((RadioButton) view).isChecked();

    // Check which radio button was clicked
    switch(view.getId()) {
        case R.id.radio_pirates:
            if (checked)
                // Pirates are the best
            break;
        case R.id.radio_ninjas:
            if (checked)
                // Ninjas rule
            break;
    }
}
```
El método que se declare en el atributo `android:onClick` debe tener una firma exactamente como se muestra arriba. 
Este método, debe ser específicamente:
- Público.
- Debe tener un retorno nulo.
- Se debe definir `View` como único parámetro (Es el view donde se hará clic).