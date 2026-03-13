# Harry Potter Characters App - Jetpack Compose

Esta es una aplicación Android moderna que consume la API de Harry Potter para mostrar una lista interactiva de personajes. Cumple con los requisitos académicos de manejo de APIs, procesamiento de datos y diseño de interfaz de usuario.

## Características Principales

- **Base de Datos**: Se muestran exactamente 100 personajes obtenidos de una API externa.
- **Información Detallada**: Cada personaje incluye 12 atributos (Nombre, Especie, Género, Casa, Fecha de Nacimiento, Magia, Ascendencia, Color de Ojos, Color de Pelo, Patronus, Actor y Estado).
- **Lista Enumerada**: Los personajes están listados del 1 al 100 para facilitar la lectura.
- **Interactividad**: Al pulsar sobre cualquier personaje en la pantalla principal, se abre un cuadro de diálogo (Dialog) con toda la información técnica.
- **Traducción**: Todos los datos técnicos han sido traducidos del inglés al español.
- **Gestión de Imágenes**: Uso de la librería Coil para cargar fotos. Incluye una imagen de respaldo para personajes que no tienen foto en la API.

## Tecnologías y Librerías

- **Lenguaje**: Kotlin.
- **UI**: Jetpack Compose (Modern Android UI).
- **Red**: Retrofit 2 + Gson Converter.
- **Imágenes**: Coil Compose.
- **Arquitectura**: MVVM (ViewModel + UI State).

## Estructura del Código Fuente

A continuación se detalla el código principal utilizado en el proyecto (MainActivity.kt):

```kotlin
package com.example.miappapi

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel
import coil.compose.AsyncImage
import com.example.miappapi.ui.theme.MiAppApiTheme
import kotlinx.coroutines.launch
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory
import retrofit2.http.GET

// 1. MODELO DE DATOS
data class HPCharFinal(
    val name: String,
    val species: String,
    val gender: String,
    val house: String,
    val dateOfBirth: String?,
    val wizard: Boolean,
    val ancestry: String,
    val eyeColour: String,
    val hairColour: String,
    val patronus: String,
    val actor: String,
    val alive: Boolean,
    val image: String
)

// 2. INTERFAZ DE API
interface HPApiFinal {
    @GET("characters")
    suspend fun getCharacters(): List<HPCharFinal>
}

// 3. CLIENTE RETROFIT
object HPClientFinal {
    private const val BASE_URL = "https://hp-api.onrender.com/api/"
    val service: HPApiFinal by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(HPApiFinal::class.java)
    }
}

// 4. VIEWMODEL
sealed interface HPState {
    object Loading : HPState
    object Error : HPState
    data class Success(val list: List<HPCharFinal>) : HPState
}

class HPViewModel : ViewModel() {
    var state: HPState by mutableStateOf(HPState.Loading)
        private set

    init { loadData() }

    fun loadData() {
        viewModelScope.launch {
            state = HPState.Loading
            try {
                val res = HPClientFinal.service.getCharacters()
                // Tomamos exactamente los primeros 100 personajes de la API
                val top100 = res.take(100)
                state = HPState.Success(top100)
            } catch (e: Exception) {
                state = HPState.Error
            }
        }
    }
}

// 5. ACTIVIDAD PRINCIPAL
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MiAppApiTheme {
                Surface(modifier = Modifier.fillMaxSize()) {
                    HPScreen()
                }
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun HPScreen(vm: HPViewModel = viewModel()) {
    var selected by remember { mutableStateOf<HPCharFinal?>(null) }

    Scaffold(
        topBar = {
            CenterAlignedTopAppBar(
                title = { Text("HARRY POTTER: 100 PERSONAJES", fontWeight = FontWeight.Bold) }
            )
        }
    ) { padding ->
        when (val s = vm.state) {
            is HPState.Loading -> Box(Modifier.fillMaxSize(), Alignment.Center) { CircularProgressIndicator() }
            is HPState.Error -> Column(Modifier.fillMaxSize(), Arrangement.Center, Alignment.CenterHorizontally) {
                Text("Error al cargar datos"); Button(onClick = { vm.loadData() }) { Text("Reintentar") }
            }
            is HPState.Success -> {
                LazyColumn(modifier = Modifier.padding(padding).fillMaxSize()) {
                    itemsIndexed(s.list) { index, char ->
                        CharacterItem(index + 1, char) { selected = char }
                        HorizontalDivider(modifier = Modifier.padding(horizontal = 16.dp))
                    }
                }
            }
        }

        if (selected != null) {
            HPDetailDialog(selected!!) { selected = null }
        }
    }
}

@Composable
fun CharacterItem(num: Int, char: HPCharFinal, onClick: () -> Unit) {
    // Imagen por defecto si no tiene
    val img = if (char.image.isNotEmpty()) char.image else "https://www.nicepng.com/png/detail/11-119114_harry-potter-silhouette-png-silhouette-of-harry-potter.png"

    Row(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { onClick() }
            .padding(16.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text(text = "$num.", fontWeight = FontWeight.Bold, modifier = Modifier.width(40.dp))
        AsyncImage(
            model = img,
            contentDescription = null,
            modifier = Modifier.size(60.dp).clip(CircleShape),
            contentScale = ContentScale.Crop
        )
        Spacer(Modifier.width(16.dp))
        Text(text = char.name, style = MaterialTheme.typography.titleLarge)
    }
}

@Composable
fun HPDetailDialog(char: HPCharFinal, onDismiss: () -> Unit) {
    val img = if (char.image.isNotEmpty()) char.image else "https://www.nicepng.com/png/detail/11-119114_harry-potter-silhouette-png-silhouette-of-harry-potter.png"

    AlertDialog(
        onDismissRequest = onDismiss,
        confirmButton = { TextButton(onClick = onDismiss) { Text("CERRAR") } },
        title = { Text(char.name, fontWeight = FontWeight.Bold) },
        text = {
            Column(
                modifier = Modifier.verticalScroll(rememberScrollState()),
                verticalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                AsyncImage(
                    model = img,
                    contentDescription = null,
                    modifier = Modifier.fillMaxWidth().height(250.dp).clip(RoundedCornerShape(12.dp)),
                    contentScale = ContentScale.Crop
                )
                Spacer(Modifier.height(8.dp))
                // 12 Atributos en español (Sin ID)
                DataRow("Nombre", char.name)
                DataRow("Especie", translate(char.species))
                DataRow("Género", if(char.gender == "male") "Masculino" else "Femenino")
                DataRow("Casa", char.house.ifEmpty { "Sin casa" })
                DataRow("Fecha de Nacimiento", char.dateOfBirth ?: "Desconocida")
                DataRow("¿Es Mago?", if(char.wizard) "Sí" else "No")
                DataRow("Ascendencia", translate(char.ancestry))
                DataRow("Color de Ojos", translate(char.eyeColour))
                DataRow("Color de Pelo", translate(char.hairColour))
                DataRow("Patronus", if(char.patronus.isEmpty()) "Ninguno" else char.patronus)
                DataRow("Actor", char.actor)
                DataRow("Estado", if(char.alive) "Vivo" else "Fallecido")
            }
        }
    )
}

@Composable
fun DataRow(label: String, value: String) {
    Column {
        Text(text = label, style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.primary)
        Text(text = value, style = MaterialTheme.typography.bodyLarge, fontWeight = FontWeight.Medium)
    }
}

fun translate(t: String): String {
    return when(t.lowercase()) {
        "human" -> "Humano"
        "half-giant" -> "Medio Gigante"
        "werewolf" -> "Hombre Lobo"
        "half-blood" -> "Mestizo"
        "pure-blood" -> "Sangre Pura"
        "muggleborn" -> "Hijo de Muggles"
        "muggle" -> "Muggle"
        "green" -> "Verde"
        "brown" -> "Marrón"
        "blue" -> "Azul"
        "grey" -> "Gris"
        "black" -> "Negro"
        "blonde" -> "Rubio"
        "red" -> "Pelirrojo"
        "white" -> "Blanco"
        else -> if(t.isEmpty()) "Desconocido" else t
    }
}
```

## Instalación

1. Clonar este repositorio.
2. Abrir con Android Studio Ladybug.
3. Asegurarse de tener conexión a internet para descargar las dependencias y los datos de la API.
4. Ejecutar en un emulador con API 26 o superior.

## Fuente de Datos
- API: [Harry Potter API (HP-API)](https://hp-api.onrender.com/)
