# 🔢 Bases Numéricas en Ciberseguridad (Hex, Bin, Dec)

En el día a día no se calcula a mano (para eso están la terminal, Python o CyberChef), pero un analista SOC **debe entender la lógica y reconocer patrones** para no quedarse ciego al leer logs, volcados de memoria o permisos.

## 1. El Puente Básico (4 bits = 1 Hex)

> **Regla de oro:** 1 carácter hexadecimal = 4 bits exactos.  
> **2 caracteres hexadecimales = 1 byte = 8 bits.**

| Hex | Dec | Binario (4 bits) | | Hex | Dec | Binario (4 bits) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | 0 | `0000` | | **8** | 8 | `1000` |
| **1** | 1 | `0001` | | **9** | 9 | `1001` |
| **2** | 2 | `0010` | | **A** | 10 | `1010` |
| **3** | 3 | `0011` | | **B** | 11 | `1011` |
| **4** | 4 | `0100` | | **C** | 12 | `1100` |
| **5** | 5 | `0101` | | **D** | 13 | `1101` |
| **6** | 6 | `0110` | | **E** | 14 | `1110` |
| **7** | 7 | `0111` | | **F** | 15 | `1111` |

* **¿Por qué se usa Hex en vez de Binario?** Un byte en binario ocupa 8 símbolos (`10101011`), pero en hexadecimal solo 2 (`AB`). Es más compacto y legible para humanos.

## 2. ¿Dónde se usa cada base en un SOC?

| Dónde lo ves | Base | Por qué | Ejemplo real |
| :--- | :--- | :--- | :--- |
| **Permisos Linux (`chmod`)** | Binario / Octal | Cada bit es un interruptor (Leer, Escribir, Ejecutar). | `755` = `111 101 101` = `rwxr-xr-x` |
| **Máscaras de red / IPv4** | Binario | La red se divide en bits de 32 posiciones. | `/24` = `11111111.11111111.11111111.00000000` |
| **Hashes (SHA-256, MD5)** | Hexadecimal | Resumen de datos en 2 caracteres por byte, fácil de comparar. | `e3b0c44298...` (64 caracteres hex = 256 bits) |
| **Volcados de memoria / PCAP** | Hexadecimal | Se alinean 16 bytes por fila; permite ver texto ASCII o cabeceras. | `4D 5A` = `MZ` (inicio de `.exe` Windows) |
| **Direcciones MAC / Errores** | Hexadecimal | 6 bytes de hardware o códigos de sistema compactos. | `00:1A:2B:3C:4D:5E` o `0x80070005` |
| **Logs de sistema / Código** | Hexadecimal (`0x...`) | El prefijo `0x` avisa de que el número es hexadecimal. | `0x1A` = 26 en decimal |

## 3. Reconocimiento Rápido (Sin calcular)

Cuando abras un hex dump, un PCAP o un log, solo reconoce patrones:

* `4D 5A` al principio → Ejecutable de Windows (`MZ` en ASCII).
* `FF D8 FF` → Cabecera de imagen JPEG.
* `50 4B 03 04` → Archivo ZIP / Office / JAR.
* `41`–`5A` en ASCII → Letras mayúsculas (`41`=A, `42`=B...).
* `61`–`7A` en ASCII → Letras minúsculas (`61`=a, `62`=b...).
* `00` repetidos → Relleno, memoria vacía o cifrado.
* `FF` → Todo a 1 (255 en decimal).

## 4. Atajos con Tecnología (Para el día a día)

No hace falta coger papel y boli. En la terminal o con Python:

```bash
# Hex a Decimal
echo $((0xAB))             # Devuelve 171

# Binario a Decimal
echo $((2#10101011))       # Devuelve 171

# Con Python
python3 -c "print(0xAB)"               # 171
python3 -c "print(hex(171))"           # 0xab
python3 -c "print(bin(171))"           # 0b10101011
