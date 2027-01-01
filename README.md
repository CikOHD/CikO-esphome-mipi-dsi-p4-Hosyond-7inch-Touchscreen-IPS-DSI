# Home Assistant - ESPHopme Builder ---- Hosyond 7 Inch Touchscreen IPS DSI Display Capacitive Screen 800 × 480 MIPI DSI Connection Driver-free Compatible with Raspberry Pi 5/4/3 Purchased on Amazon ... [Link](https://www.amazon.de/-/en/Hosyond-Touchscreen-Capacitive-Connection-Driver-free/dp/B0FDQ82P3Y/ref=sr_1_3?crid=1Y3V5OCJIT4Y5&dib=eyJ2IjoiMSJ9.hfMVLKOBbbhXc2-H6Of4214aUbAjeBWx7TLPChWejKFArLjXVzTCcp96ltbPTCeAhoKiwdZb9Q_jeX04iGiWWSoUJ4sSlpWmewiTevEEbh3VbDPYDjF6Mi4jf7L_33Kogssgx2pRktbqIu_m3zCOXfgyRYu-JrfPwtC1RQg1ZeP0rLq6OOknuBki2SAEaP_eVMexNpukzTUMikDbsu_sb3mNx_qePzYvv4H6NRkmUpo.tX37j_-zefkXUMWDp47XZoeQW9Xs01WjQTri_cBeJQ0&dib_tag=se&keywords=Hosyond%2B7%2BInch%2BTouchscreen%2BIPS%2BDSI%2BDisplay%2BCapacitive%2BScreen%2B800%2B%C3%97%2B480%2BMIPI%2BDSI%2BConnection%2BDriver-free%2BCompatible%2Bwith%2BRaspberry%2BPi%2B5%2F4%2F3&qid=1798747075&sprefix=hosyond%2B7%2Binch%2Btouchscreen%2Bips%2Bdsi%2Bdisplay%2Bcapacitive%2Bscreen%2B800%2B480%2Bmipi%2Bdsi%2Bconnection%2Bdriver-free%2Bcompatible%2Bwith%2Braspberry%2Bpi%2B5%2F4%2F3%2Caps%2C112&sr=8-3&th=1)

Home Assistant - ESPHome Builder
Both the touch functionality and the screen itself work—something I couldn't get to work with the original drivers. 
I used `- display: - platform: mipi_dsi` as a base.

Place `ft5x06` (for touch screen) and `mipi_dsi` (for the image on the screen) into the folder where your `.YAML` file is saved. ... `my_components/` or via a direct link to GIT...
```
external_components:
  - source:
      type: git
      url: https://github.com
      ref: main
    components: [ mipi_dsi, ft5x06 ]
    refresh: 0s
```


If we start from the beginning... First, editing the YAML... Thats for  -  JC-ESP32P4-M3-DEV
```
Adding to the .YAML .... 
esphome: 
.
.
.
  on_boot:
    priority: 650
    then:
      - lambda: |-
          // Točno zaporedje rpi_dsi_power_on() za ATTINY FW v2 (0x45)
          id(display_i2c).write_byte(0x83, 0x00);  // REG_PORTC: reset mostu, LCD in dotika
          delay(10);
          id(display_i2c).write_byte(0x81, 0x04);  // REG_PORTA: PA_LCD_LR
          delay(10);
          id(display_i2c).write_byte(0x82, 0x80);  // REG_PORTB: PB_LCD_MAIN
          delay(10);
          id(display_i2c).write_byte(0x83, 0x01);  // REG_PORTC: PC_LED_EN
          delay(80);
          id(display_i2c).write_byte(0x83, 0x0F);  // REG_PORTC: sprosti reset mostu, LCD in dotika
          delay(8);
          id(display_i2c).write_byte(0x8d, 0x04);  // REG_ADDR_H
          delay(8);
          id(display_i2c).write_byte(0x8c, 0x7c);  // REG_ADDR_L
          delay(8);
          id(display_i2c).write_byte(0x90, 0x00);  // REG_WRITE_DATA_H
          delay(8);
          id(display_i2c).write_byte(0x91, 0x00);  // REG_WRITE_DATA_L
          delay(100);
          id(display_i2c).write_byte(0x86, 0xFF);  // REG_PWM: polna svetlost
          delay(100);
#      - script.execute: backlight_wake 

psram:
  mode: hex
  speed: 200MHz

# IO domain power supply for SDIO/TF slot (channel 4)
esp_ldo:
  - channel: 4
    voltage: passthrough
# IO domain power supply for the Hosyond 7" MIPI-DSI display (model H043EU / ASIN B0FDQ82P3Y)
  - channel: 3
    voltage: 2.5V

#I2C - Enabling the bus for the touchscreen ..... on the Hosyond 7" MIPI-DSI Display (model H043EU / ASIN B0FDQ82P3Y)
i2c:
  - id: bus_touch
    sda: GPIO7
    scl: GPIO8
    scan: true
    frequency: 400kHz

# 3. Testni MIPI-DSI zaslon (800x480)
display:
  - platform: mipi_dsi
    id: main_display
    model: CUSTOM
    dimensions:
      width: 800
      height: 480
    color_depth: 24
    pixel_mode: 24bit
    byte_order: little_endian
    color_order: rgb
    lanes: 1
    pclk_frequency: 27.7MHz
    hsync_pulse_width: 2
    hsync_back_porch: 45
    hsync_front_porch: 131
    vsync_pulse_width: 2
    vsync_back_porch: 22
    vsync_front_porch: 7
    lane_bit_rate: 700Mbps
    draw_rounding: 2
    init_sequence: []
    rotation: 0
    update_interval: 5s
    lambda: |-
      it.filled_rectangle(0, 0, 800, 480, Color::BLACK);
      it.rectangle(50, 50, 700, 380, Color::WHITE);
      it.rectangle(51, 51, 698, 378, Color::WHITE);
      it.rectangle(52, 52, 696, 376, Color::WHITE);
      it.filled_rectangle(300, 190, 200, 100, Color(0, 255, 0));

external_components:
  - source:
      type: local
      path: my_components
    components: [ft5x06, mipi_dsi]

touchscreen:
  - platform: ft5x06
    id: main_touch
    i2c_id: bus_touch
    address: 0x38
    transform:
      mirror_x: true
      mirror_y: true
    on_touch:
      - lambda: |-
          ESP_LOGI("TOUCH", "Dotik: x=%d, y=%d", touch.x, touch.y);
    
```
