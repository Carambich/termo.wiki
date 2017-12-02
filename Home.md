#define REMOTEXY_MODE__ESP8266_HARDSERIAL_POINT
#include <RemoteXY.h>
#include <OneWire.h>
byte _d18x2x1Addr[8]={0x28, 0xFF, 0xCE, 0x3A, 0x81, 0x17, 0x5, 0xEF};

#define REMOTEXY_SERIAL Serial
#define REMOTEXY_SERIAL_SPEED 9600
#define REMOTEXY_WIFI_SSID "FaryLink_4ABCDC"
#define REMOTEXY_WIFI_PASSWORD ""
#define REMOTEXY_SERVER_PORT 6377
#pragma pack(push, 1)
uint8_t RemoteXY_CONF[] = {1, 10, 84, 0, 8, 16, 0, 4, 128, 25, 40, 58, 7, 6, 26, 67, 1, 71, 6, 18, 11, 1, 26, 5, 129, 0, 7, 9, 48, 6, 12, 84, 101, 109, 112, 101, 114, 97, 116, 117, 114, 101, 32, 114, 101, 97, 108, 44, 32, 67, 0, 67, 1, 71, 19, 19, 11, 1, 26, 5, 129, 0, 7, 22, 53, 6, 12, 84, 101, 109, 112, 101, 114, 97, 116, 117, 114, 101, 32, 115, 101, 116, 117, 112, 44, 32, 67, 0};
struct {
signed char temp_2;
char temp_1[5];
char temp_S[5];
 unsigned char connect_flag;
} RemoteXY;
#pragma pack(pop) 
OneWire  _ow13(13);
float _gtv2;
int _gtv5;
bool _trgrt5 = 0;
bool _trgrt5I = 0;
bool _trgrt1 = 0;
bool _trgrt1I = 0;
bool _trgs2 = 0;
unsigned long _d18x2x1Tti = 0UL;
float _d18x2x1O = 0.00;
void setup()
{
RemoteXY_Init ();
pinMode(2, OUTPUT);

}
void loop()
{RemoteXY_Handler  ();





//Плата:1
if(_isTimer(_d18x2x1Tti, 1000)) {
_d18x2x1Tti = millis(); 
_d18x2x1O=  _readDS18_ow13(_d18x2x1Addr, 0);}
if (((_d18x2x1O)) <= ((map(((RemoteXY.temp_2)), (0), (100), (15), (35))))) { if (_trgrt5I) { _trgrt5 = 0;} else {_trgrt5 = 1; _trgrt5I = 1;} } else {_trgrt5 = 0; _trgrt5I = 0;}; 
 if(_trgrt5) _trgs2 = 1;
if(_trgrt1) _trgs2 = 0;
if (((_d18x2x1O)) >= (((map(((RemoteXY.temp_2)), (0), (100), (15), (35))))+(1))) { if (_trgrt1I) { _trgrt1 = 0;} else {_trgrt1 = 1; _trgrt1I = 1;} } else {_trgrt1 = 0; _trgrt1I = 0;}; 
 _gtv2 = (_d18x2x1O);
digitalWrite(2, !(_trgs2));
_gtv5 = (map(((RemoteXY.temp_2)), (0), (100), (15), (35)));
(( _floatToStringWitRaz(_gtv2,2))).toCharArray((RemoteXY.temp_1), 5);
((String(_gtv5, DEC))).toCharArray((RemoteXY.temp_S), 5);




}
String  _floatToStringWitRaz(float value, int raz)
{
 
  return String(value,raz);
}
bool _isTimer(unsigned long startTime, unsigned long period )
  {
  unsigned long currentTime;
currentTime = millis();
if (currentTime>= startTime) {return (currentTime>=(startTime + period));} else {return (currentTime >=(4294967295-startTime+period));}
  }
float _convertDS18x2xData(byte type_s, byte data[12])
{
  int16_t raw = (data[1] << 8) | data[0];
  if (type_s) 
  {
  raw = raw << 3; 
  if (data[7] == 0x10) { raw = (raw & 0xFFF0) + 12 - data[6]; }
  }
else 
  {
   byte cfg = (data[4] & 0x60);
   if (cfg == 0x00) raw = raw & ~7;   else if (cfg == 0x20) raw = raw & ~3;  else if (cfg == 0x40) raw = raw & ~1;
  }
return  (float)raw / 16.0;
}
float _readDS18_ow13(byte addr[8], byte type_s)
{  byte data[12];
byte i;
_ow13.reset();
_ow13.select(addr);
_ow13.write(0xBE);
for ( i = 0; i < 9; i++) {
 data[i] = _ow13.read();}
_ow13.reset();
_ow13.select(addr);
_ow13.write(0x44, 1);
return _convertDS18x2xData(type_s, data);}