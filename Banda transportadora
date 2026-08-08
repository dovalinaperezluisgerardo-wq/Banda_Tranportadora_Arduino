#include <LiquidCrystal.h>

// LCD paralelo: RS, E, D4, D5, D6, D7
LiquidCrystal lcd(12, 11, 5, 4, 3, 6);
// Cambia estos pines por los que uses tú ^


// Variables sistema
bool sistemaEncendido = false;
int objetoActual = 0, totalObjetos = 0, numeroBanda = 0;
bool bandaActiva = false, enParo = false, esperaInicio = true;
unsigned long tiempoInicioBanda = 0, tiempoInicioParo = 0;
unsigned long tiempoPausado = 0;
unsigned long tiempoParo = 1000;
int totalBandas = 4;

// ⏱️ TIEMPOS POR BANDA EN MILISEGUNDOS
unsigned long tiemposBanda[5] = {0, 6000, 9000, 7000, 5000};

// 🛡️ ANTI-REBOTE
unsigned long ultimoSensorInicio = 0, ultimoSensorFin = 0, ultimoSensorEscaneo = 0;
const unsigned long debounceTiempo = 200;

// 📱 LCD ESTABLE
String lcdLinea1 = "", lcdLinea2 = "";
unsigned long ultimoUpdateLCD = 0;
const unsigned long lcdUpdateInterval = 500;

void setup() {
  Serial.begin(9600);
  lcd.begin(16, 2); // ← 16 columnas, 2 filas
  mostrarLCD("SISTEMA LISTO", "Presiona boton");

  pinMode(BOTON_ENCENDIDO, INPUT_PULLUP);
  pinMode(SENSOR_ESCANEO, INPUT_PULLUP);
  pinMode(SENSOR_INICIO, INPUT_PULLUP);
  pinMode(SENSOR_FIN, INPUT_PULLUP);
  pinMode(LED_BANDAS, OUTPUT);

  digitalWrite(LED_BANDAS, LOW);
  Serial.println("✅ SISTEMA LISTO - LCD 2x16 Paralelo");
}

void loop() {
  if (!sistemaEncendido && digitalRead(BOTON_ENCENDIDO) == LOW) {
    delay(300);
    encenderSistema();
    while(digitalRead(BOTON_ENCENDIDO) == LOW);
    return;
  }

  if (sistemaEncendido) controlarSensores();
  actualizarLCDsinParpadeo();
  delay(50);
}

void encenderSistema() {
  sistemaEncendido = true;
  objetoActual = totalObjetos = numeroBanda = 0;
  esperaInicio = true;
  bandaActiva = enParo = false;
  tiempoPausado = 0;
  digitalWrite(LED_BANDAS, LOW);
  mostrarLCD("ESPERA INICIO", "Obj:0/0");
  Serial.println("🎬 SISTEMA ACTIVO");
}

void controlarSensores() {
  unsigned long ahora = millis();

  // 🟢 SENSOR INICIO
  if (digitalRead(SENSOR_INICIO) == LOW &&
      (ahora - ultimoSensorInicio > debounceTiempo)) {
    ultimoSensorInicio = ahora;
    if (esperaInicio) {
      esperaInicio = false;
      objetoActual++;
      numeroBanda = 1;
      tiempoInicioBanda = ahora;
      tiempoPausado = 0;
      bandaActiva = true;
      digitalWrite(LED_BANDAS, HIGH);
      Serial.println("🚀 INICIO OBJ" + String(objetoActual) + " B1 Max:" + String(tiemposBanda[1]/1000) + "s");
    }
  }

  // 🔴 SENSOR FIN solo banda 4
  if (digitalRead(SENSOR_FIN) == LOW &&
      numeroBanda == 4 && bandaActiva &&!enParo &&
      (ahora - ultimoSensorFin > debounceTiempo)) {
    ultimoSensorFin = ahora;
    unsigned long tiempoTotal = (ahora - tiempoInicioBanda - tiempoPausado) / 1000;
    totalObjetos++;
    esperaInicio = true;
    bandaActiva = false;
    digitalWrite(LED_BANDAS, LOW);
    Serial.println("✅ OBJ" + String(objetoActual) + " TERMINADO en " + String(tiempoTotal) + "s");
  }

  // 🟡 SENSOR ESCANEO
  if (digitalRead(SENSOR_ESCANEO) == LOW &&!enParo && bandaActiva &&
      (ahora - ultimoSensorEscaneo > debounceTiempo)) {
    ultimoSensorEscaneo = ahora;
    enParo = true;
    tiempoInicioParo = ahora;
    digitalWrite(LED_BANDAS, LOW);
    Serial.println("⏸️ ESCANEANDO B" + String(numeroBanda));
  }

  // Termina escaneo después de 1 segundo - PAUSA SIN REINICIAR
  if (enParo && (ahora - tiempoInicioParo >= tiempoParo)) {
    enParo = false;
    bandaActiva = true;
    tiempoPausado += tiempoParo;
    digitalWrite(LED_BANDAS, HIGH);
    Serial.println("▶️ FIN INSPECCION - Continua conteo");
  }

  // Timeout = cambio de banda por tiempo
  if (!enParo && bandaActiva && numeroBanda >= 1 && numeroBanda <= 4) {
    unsigned long tiempoRealTranscurrido = ahora - tiempoInicioBanda - tiempoPausado;
    if (tiempoRealTranscurrido >= tiemposBanda[numeroBanda]) {
      numeroBanda++;
      if (numeroBanda > 4) numeroBanda = 4;
      tiempoInicioBanda = ahora;
      tiempoPausado = 0;
      Serial.println("⏰ TIMEOUT → B" + String(numeroBanda) + " Max:" + String(tiemposBanda[numeroBanda]/1000) + "s");
    }
  }
}

void mostrarLCD(String linea1, String linea2) {
  lcd.clear();
  lcd.setCursor(0,0); lcd.print(linea1.substring(0,16));
  lcd.setCursor(0,1); lcd.print(linea2.substring(0,16));
  lcdLinea1 = linea1; lcdLinea2 = linea2;
}

void actualizarLCDsinParpadeo() {
  unsigned long ahora = millis();
  if (ahora - ultimoUpdateLCD < lcdUpdateInterval) return;

  unsigned long tiempoTrans = 0;
  if (!esperaInicio) {
    tiempoTrans = (ahora - tiempoInicioBanda - tiempoPausado) / 1000;
  }

  unsigned long tiempoMax = (numeroBanda >= 1 && numeroBanda <= 4)? tiemposBanda[numeroBanda]/1000 : 0;

  String nuevaL1, nuevaL2;
  if (esperaInicio) {
    nuevaL1 = "ESPERA INICIO";
    nuevaL2 = "Obj:" + String(objetoActual) + "/" + String(totalObjetos);
  } else if (enParo) {
    nuevaL1 = "Obj:" + String(objetoActual);
    nuevaL2 = "INSPECCION";
  } else {
    nuevaL1 = "Obj" + String(objetoActual) + " B" + String(numeroBanda);
    nuevaL2 = String(tiempoTrans) + "s/" + String(tiempoMax) + "s";
  }

  if (nuevaL1!= lcdLinea1 || nuevaL2!= lcdLinea2) {
    mostrarLCD(nuevaL1, nuevaL2);
  }
  ultimoUpdateLCD = ahora;
}