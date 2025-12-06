#define F_CPU 16000000UL //configuraciones
#include <avr/io.h>
#include <util/delay.h>
#include <stdio.h>


#define RS PB0  // Pin 8 
#define EN PB1  // Pin 9 

// Declaración de funciones
void lcd_cmd(unsigned char cmd);
void lcd_write(unsigned char data);
void lcd_init(void);
void lcd_clear(void);
void lcd_set_cursor(unsigned char row, unsigned char col);
void lcd_string(const char* str);
void adc_init(void);
unsigned int adc_read(unsigned char channel);


void adc_init(void){ // LECTURA DEL ADC
    DDRC &= ~(1 << PC0);  // Configurar A0 (PC0) como ENTRADA
    
    // ADMUX: Configuración del multiplexor del ADC
    ADMUX = (1 << REFS0);  // REFS0=1, REFS1=0  Vref = AVcc (5V)
    
    // ADCSRA: Configuración y control del ADC
    // ADEN: Habilitar ADC
    // ADPS2:0 = 111  Prescaler de 128 (16MHz/128 = 125kHz)
    ADCSRA = (1 << ADEN) | (1 << ADPS2) | (1 << ADPS1) | (1 << ADPS0);
    
    _delay_us(20);  // Tiempo de estabilización del ADC
}

unsigned int adc_read(unsigned char channel){ // LECTURA DEL ADC
    ADMUX = (ADMUX & 0xF0) | (channel & 0x0F);
    _delay_us(10);  
    
    ADCSRA |= (1 << ADSC);  // Iniciar conversión (Start Conversion)
    
    while(ADCSRA & (1 << ADSC));
    
    return ADC;  // Retornar resultado de 10 bits (0-1023)
}

void lcd_send_nibble(unsigned char nibble, unsigned char rs){  // ENVÍO DE NIBBLE AL LCD (MODO 4 BITS)
    PORTD &= 0x0F;  // Limpiar nibble superior (mantener D0-D3)
    PORTD |= (nibble & 0xF0);  // Colocar nibble en D4-D7
    
    if(rs)
        PORTB |= (1 << RS);   // RS=1: modo DATO
    else
        PORTB &= ~(1 << RS);  // RS=0: modo COMANDO
    
    PORTB |= (1 << EN);   // EN = 1
    _delay_us(1);
    PORTB &= ~(1 << EN);  // EN = 0 (flanco descendente ejecuta la operación)
    _delay_us(50);
}

void lcd_cmd(unsigned char cmd){
    lcd_send_nibble(cmd & 0xF0, 0);
    lcd_send_nibble((cmd << 4) & 0xF0, 0);
    _delay_ms(2);
}

void lcd_write(unsigned char data){
    lcd_send_nibble(data & 0xF0, 1);
    lcd_send_nibble((data << 4) & 0xF0, 1);
    _delay_ms(2);
}

void lcd_init(void){  // INICIALIZACIÓN DEL LCD EN MODO 4 BITS
    DDRD |= 0xF0;  // D4-D7 (pines 4-7 de Arduino) como salida
    DDRB |= (1 << RS) | (1 << EN);  // RS y EN como salida
    
    _delay_ms(50);  // Esperar inicialización del LCD
    
    // SECUENCIA DE INICIALIZACIÓN EN MODO 4 BITS
    lcd_send_nibble(0x30, 0);  // Función set: modo 8 bits
    _delay_ms(5);
    lcd_send_nibble(0x30, 0);  // Repetir
    _delay_us(150);
    lcd_send_nibble(0x30, 0);  // Repetir
    lcd_send_nibble(0x20, 0);  // Cambiar a modo 4 bits
    
    // CONFIGURACIÓN FINAL DEL LCD
    lcd_cmd(0x28);  // 4 bits, 2 líneas, fuente 5x8
    lcd_cmd(0x0C);  // Display ON, cursor OFF, parpadeo OFF
    lcd_cmd(0x06);  // Modo incremento automático
    lcd_cmd(0x01);  // Limpiar pantalla
    _delay_ms(2);
}

void lcd_clear(void){
    lcd_cmd(0x01);
    _delay_ms(2);
}

void lcd_set_cursor(unsigned char row, unsigned char col){
    if(row == 1)
        lcd_cmd(0x80 + (col - 1));
    else
        lcd_cmd(0xC0 + (col - 1));
}

void lcd_string(const char *str){
    while(*str){
        lcd_write(*str++);
    }
}

int main(void){
    unsigned int raw;  // Valor RAW del ADC (0-1023)
    unsigned int mv;   // Voltaje en milivolts
    char buffer[16];   // Buffer para sprintf
    
    lcd_init();   // Inicializar LCD
    adc_init();   // Inicializar ADC
    lcd_clear();
    
    while(1){
        raw = adc_read(0);  // Leer canal A0
        
        // Convertir valor ADC a milivoltios
        // Fórmula: mV = (raw * Vref_mV) / resolución_ADC
        // mV = (raw * 5000) / 1023
        mv = ((unsigned long)raw * 5000UL) / 1023UL;
        
        // MOSTRAR EN LCD
        lcd_set_cursor(1, 1);
        sprintf(buffer, "RAW: %4u     ", raw);
        lcd_string(buffer);
        
        lcd_set_cursor(2, 1);
        sprintf(buffer, "mV:  %4u     ", mv);
        lcd_string(buffer);
        
        _delay_ms(150);  // Actualizar cada 150ms
    }
    
    return 0;
}