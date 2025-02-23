Most common temperature sensor in this type applications is a [Thermocouple](https://en.wikipedia.org/wiki/Thermocouple), in particular type K because are the most common type, cheap and their characteristics are more than enough for reflow applications.

## Type K thermocouple characteristics

| Characteristic | Value |
| ------------- | ------------- |
| Materials | Nickel-Chromium / Nickel-Alumel|
| Temperature Range  | -40 to 250 °C limited by the wire  |
| Accuracy  | +/- 2.2C or +/- .75%  |
| Sensitivity  | 41 μV/°C  |

## Working principle
A **Type K thermocouple** is a temperature sensor based on the **Seebeck effect**, where the junction of two different metals (**chromium** and **aluminum**) generates a voltage proportional to the temperature difference between its ends.

![image](https://github.com/user-attachments/assets/fbaed21c-6a62-49b3-97e6-3b1b9612d012)
*See Fluke [Thermocouple theory](https://www.flukeprocessinstruments.com/en-us/thermal-profiling-technology/thermocouple-theory)*

### Thermocouple Junctions  

- **Hot junction**: The point where temperature is measured and the electrical signal is generated.  
- **Cold junction (or reference junction)**: Located at the connection end, its temperature must be known for accurate measurement.  

### Voltage Measurement  

The generated voltage is small (microvolts to millivolts) and requires **amplification** and **cold junction compensation**. The latter adjusts the reading based on the reference junction temperature. Finally, the corrected voltage is converted into temperature using a calibration table or a polynomial equation.

### Using the MAX6675 for Thermocouple Measurement  

The **MAX6675** is a popular integrated circuit designed for reading **Type K thermocouples**. It performs **signal amplification, cold junction compensation, and analog-to-digital conversion (ADC)**, outputting the temperature directly in a digital format via **SPI (Serial Peripheral Interface)**.  

#### Key Features of the MAX6675:  
- **Temperature range**: 0°C to 1024°C  
- **Resolution**: 0.25°C per bit  
- **Cold junction compensation**: Built-in for accurate readings  
- **SPI interface**: Simple communication with microcontrollers  
- **Low power consumption**  

By using the **MAX6675**, microcontrollers can easily read **Type K thermocouples** without requiring complex signal conditioning circuits, making it a practical solution for many temperature measurement applications.  

### Buy links

#### Thermocouple

- [DigiKey thermocouple K](https://www.digikey.com/es/products/detail/flir-extech/TP870/7786210) 
- [MercadoLibre thermocouple K](https://articulo.mercadolibre.com.ar/MLA-743472999-sonda-termocupla-k-para-multimetro-tester-cable-1m-itytarg-_JM#polycard_client=search-nordic&position=28&search_layout=stack&type=item&tracking_id=96461a01-0201-4551-9afd-1b35cefe71ca) 

#### Socket

- [MercadoLibre panel mount thermocouple socket](https://articulo.mercadolibre.com.ar/MLA-1462591587-ficha-compensada-para-termocupla-hembra-stand-panel-curva-k-_JM#polycard_client=search-nordic&position=16&search_layout=stack&type=item&tracking_id=6cf99b85-276d-45ed-8f4a-8c44164ced54) 
- [MercadoLibre thermocouple socket](https://www.mercadolibre.com.ar/ficha-compensada-para-termocupla-hembra-mini-tipo-k/up/MLAU365763098#polycard_client=search-nordic&searchVariation=MLAU365763098&wid=MLA1755817364&position=8&search_layout=stack&type=product&tracking_id=f7321d39-6412-419d-acca-00fe8973a3bf&sid=search )
- [DigiKey PCB mount thermocouple socket](https://www.digikey.com/es/products/detail/labfacility-ltd/XE-1139-001/24771007 )
- [DigiKey panel screw mount thermocouple socket](https://www.digikey.com/es/products/detail/labfacility-ltd/XE-1138-001/24770999) 
- [DigiKey panel mount thermocouple socket](https://www.digikey.com/es/products/detail/labfacility-ltd/XE-1437-001/24771015) 

#### MAX6675 IC

- [MercadoLibre MAX6675 breakout board](https://articulo.mercadolibre.com.ar/MLA-706568014-sensor-de-temperatura-max6675-para-termocupla-k-_JM#reco_item_pos=3&reco_backend=item_decorator&reco_backend_type=function&reco_client=home_items-decorator-legacy&reco_id=7e7b7486-2796-43d5-aaa4-00f904a09cc1&reco_model=&c_id=/home/second-best-navigation-trend-recommendations/element&c_uid=5cc5ce65-3cee-4245-8e9f-87e706b3114b&da_id=second_best_navigation_trend&da_position=3&id_origin=/home/dynamic_access&da_sort_algorithm=ranker)
- [DigiKey MAX6675 IC](https://www.digikey.com/es/products/detail/analog-devices-inc-maxim-integrated/MAX6675ISA-T/1521568)