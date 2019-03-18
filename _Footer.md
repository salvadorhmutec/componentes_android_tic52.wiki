Un EditText es la expansión de un TextView con la capacidad de editar su  contenido para recibir texto por parte del usuario. Visualmente estos proyectan una línea inferior del color del acento del tema y un texto auxiliar llamado hint que representa el contenido asociado al view.

**Por ejemplo    (Vamos a realizar el ejemplo que se muestra en la aplicación) **
1. Crea un nuevo proyecto en Android Studio.
   1.1 Indica el nombre del proyecto "Edit Text".
   1.2 Indica el dominio del proyecto (Puedes cambiarlo o dejar el que se crea por default).
   1.3 Indica la ubicación del nuevo proyecto.
2. Usa el SDK que desees (Puede ser el mismo que el de tu teléfono).
3. Añade un Empty Activity al proyecto.
4. Puedes mantener el Activity que se crea o puedes modificar el nombre.
5. Da clic en finalizar si ya realizaste lo anterior.

6. Ahora abre el archivo activity_main.xml y agrega el siguiente código:

<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <EditText
        android:id="@+id/edtNumero1"
        android:layout_width="313dp"
        android:layout_height="85dp"
        android:layout_marginStart="38dp"
        android:layout_marginTop="41dp"
        android:layout_marginEnd="33dp"
        android:layout_marginBottom="40dp"
        android:ems="10"
        android:hint="Número 1"
        android:inputType="textPersonName"
        app:layout_constraintBottom_toTopOf="@+id/edtNumero2"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <EditText
        android:id="@+id/edtNumero2"
        android:layout_width="313dp"
        android:layout_height="85dp"
        android:layout_marginStart="38dp"
        android:layout_marginTop="40dp"
        android:layout_marginEnd="33dp"
        android:layout_marginBottom="64dp"
        android:ems="10"
        android:hint="Número 2"
        android:inputType="textPersonName"
        app:layout_constraintBottom_toTopOf="@+id/btnSumar"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/edtNumero1" />

    <Button
        android:id="@+id/btnSumar"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="64dp"
        android:layout_marginBottom="148dp"
        android:text="Sumar"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/edtNumero2" />
</android.support.constraint.ConstraintLayout>

**NOTA: Este código solo te creara el diseño de la aplicación.**

7. Abre MainActivity.java para definir el método calcularSuma(). 

import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Button suma = (Button)findViewById(R.id.btnSumar);
        suma.setOnClickListener(OkListener);
    }
    private View.OnClickListener OkListener = new View.OnClickListener(){

        public void onClick(View view){
            calcularSuma();
        }

    };

    public void calcularSuma(){

        EditText numero1 = (EditText)findViewById(R.id.edtNumero1);
        EditText numero2 = (EditText)findViewById(R.id.edtNumero2);
        float Numero1 =  Float.parseFloat(numero1.getText().toString());
        float Numero2 =  Float.parseFloat(numero2.getText().toString());
        float totalSuma = Numero1 + Numero2;
        Toast.makeText(this, "El resultado de la suma es: " + totalSuma,Toast.LENGTH_LONG).show();
    }
}

Aquí lo que hacemos es mandar a llamar los datos insertados en los EditText para posteriormente modificar el tipo de dato, ya que los EditText inicialmente son e tipo String, por lo cual es necesario modificarlo para poder realizar la suma de nuestros números.

En el ejemplo estamos utilizando datos flotantes para que se puedan aceptar valores enteros con punto decimal.

**NOTA: Un toast es un mensaje que se muestra en pantalla durante unos segundos al usuario para luego volver a desaparecer automáticamente sin requerir ningún tipo de actuación por su parte.**

