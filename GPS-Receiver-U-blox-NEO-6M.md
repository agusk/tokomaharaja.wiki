_Tutorial ini dibuat untuk membantu para pembeli dan pelanggan toko Maharaja, https://www.tokopedia.com/tokomaharaja. Dengan membeli produk-produk toko Maharaja maka anda secara tidak langsung membantu atau mendonasi proyek ini._

## Menghubungkan GPS Receiver U-blox NEO-6M ke Arduino

Pada tutorial ini digunakan modul GPS Receiver U-blox NEO-6M, https://www.tokopedia.com/tokomaharaja/gps-receiver-u-blox-neo-6m-module-for-arduino-and-raspberry-pi-23 , dan Arduino board. Disini saya menggunakan Arduino Uno R3.

Berikut ini wiring nya:
* Modul GPS VCC dihubungkan ke 5V atau V3.3 Arduino
* Modul GPS GND dihubungkan ke GND Arduino
* Modul GPS TX dihubungkan ke digital pin 5 Arduino
* Modul GPS VCC dihubungkan ke digital pin 11 Arduino
* Modul GPS PPS dihubungkan ke GND Arduino


## Membuat Program
Modul GPS memiliki output TTL sehingga kita bisa lansgung menggunakannya melalui modul Serial. Disini kita menggunakan SoftwareSerial untuk membaca data dari TTL. Sedangkan untuk parsing data GPS kita menggunakan TinyGPS, https://github.com/mikalhart/TinyGPS . Unduh library TinyGPS dan letakan ke folder Arduino libraries dimana instalasi Arduino IDE anda. Tutup dan buka lagi Arduino IDE sehingga tool ini memuat library TinyGPS kedalamnya.

Buka program Arduino IDE dan tulis kode program Sketch berikut ini

    #include <SoftwareSerial.h>
    #include <TinyGPS.h>
    
    // D5   >>>  Rx, D11   >>>  Tx
    SoftwareSerial gps(5, 11);  // RX, TX
    char val;
    TinyGPS gps_mod;
    
    void setup() {
      Serial.begin(9600);
      pinMode(13, OUTPUT);      
      gps.begin(9600);
      Serial.println("GPS On..");
    }
    
    void loop() {
      bool newData = false;
      unsigned long chars;
      unsigned short sentences, failed;
    
      // read GPS position every 3 seconds
      for (unsigned long start = millis(); millis() - start < 3000;) {
        while (gps.available()){
          char c = gps.read();
          //Serial.println(c);
          if (gps_mod.encode(c))
            newData = true;
        }
      }
    
      if (newData) {
        float flat, flon;
        unsigned long age;
    
        digitalWrite(13, HIGH);
        gps_mod.f_get_position(&flat, &flon, &age);
        print_data("LAT=");
        print_num_data(flat == TinyGPS::GPS_INVALID_F_ANGLE ? 0.0 : flat, 6);
        print_data(" LON=");
        print_num_data(flon == TinyGPS::GPS_INVALID_F_ANGLE ? 0.0 : flon, 6);
        print_data(" SAT=");
        print_num_data(gps_mod.satellites() == TinyGPS::GPS_INVALID_SATELLITES ? 0 : gps_mod.satellites());
        print_data(" PREC=");
        print_num_data(gps_mod.hdop() == TinyGPS::GPS_INVALID_HDOP ? 0 : gps_mod.hdop());
    
        break_line();
        digitalWrite(13, LOW);
      }
    }
    
    void print_data(char msg[30]) {
      Serial.print(msg);      
    }
    void print_num_data(float msg,int n) {
      Serial.print(msg, n);      
    }
    void print_num_data(int msg) {
      Serial.print(msg);      
    }
    void break_line() {
      Serial.println("");      
    }


Simpan dan unggah program ini kedalam Arduino Uno.

## Testing
Buka Serial Monitor untuk melihat hasil data GPS.