# Inversiones

Programa para Windows que muestra cotizaciones de criptomonedas, acciones de EE. UU., CEDEARs y dólar, y lleva el registro de tus inversiones en pesos y en dólares.

### [Descargar Inversiones 1.0.2 para Windows](https://github.com/AngelLopez64/APP-INVERSIONES/raw/main/Inversiones%20Setup%201.0.2.exe)

Pesa 98 MB. Necesitás Windows 10 u 11 de 64 bits y conexión a internet.

## Instalación

1. Descargá el instalador con el enlace de arriba.
2. Abrí `Inversiones Setup 1.0.2.exe`.
3. Si Windows muestra el aviso "Windows protegió su PC", tocá **Más información** y después **Ejecutar de todas formas**. Aparece porque el instalador no tiene firma digital. Si querés, antes podés [comprobar el archivo](#seguridad-del-archivo).
4. Seguí los pasos del instalador.
5. Abrí **Inversiones** desde el acceso directo del escritorio.
6. En la bienvenida, pegá tu clave de Twelve Data o tocá **Seguir sin clave**. Podés cargarla más tarde desde **Configuración**.

## Qué funciona sin clave

La clave es gratuita y opcional. Solo hace falta para una parte de las acciones de EE. UU.

| Función | Sin clave | Con clave |
|---|---|---|
| Criptomonedas: precios y gráficos | Sí | Sí |
| Dólar: precios y gráficos | Sí | Sí |
| CEDEARs: precios y gráficos | Sí | Sí |
| Mis inversiones, copias de seguridad y PDF | Sí | Sí |
| Acciones de EE. UU.: precio | Sí | Sí |
| Acciones de EE. UU.: gráficos | **No** | Sí |
| Acciones de EE. UU.: buscar por nombre de empresa | **No**, solo por símbolo (AAPL) | Sí |
| Algunos ETF, como SPY, QQQ y DIA | **No** | Sí |

Si cargás una compra de acciones de EE. UU. sin clave, el precio de esa fecha no se completa solo y tenés que escribirlo.

## Cómo conseguir la clave

1. Creá una cuenta gratuita en [twelvedata.com](https://twelvedata.com/register).
2. Copiá tu clave (API key).
3. En el programa, abrí **Configuración**, pegá la clave y tocá **Guardar**.

La clave se guarda cifrada en tu PC y solo se usa para consultar a Twelve Data. Es personal, no la compartas.

## Seguridad del archivo

El 29/12/2026 se analizó este instalador con Microsoft Defender (firmas 1.469.20.0) y no se encontraron amenazas:

```
Scanning Inversiones Setup 1.0.2.exe found no threats.
```

También está analizado en VirusTotal, que lo revisa con muchos antivirus a la vez. Al 29/12/2026, ninguno detectó amenazas (0 detecciones):

**[Ver el resultado en VirusTotal](https://www.virustotal.com/gui/file/fe949aaf790018b7731173e94c05e523ef055cf65b1ba812a1aff0cc7072bfcf)**

Si preferís comprobarlo por tu cuenta, subí el instalador que descargaste a [virustotal.com](https://www.virustotal.com/gui/home/upload), sin abrirlo.

Para confirmar que tu descarga es igual al archivo analizado, abrí PowerShell en la carpeta donde está y ejecutá:

```powershell
Get-FileHash "Inversiones Setup 1.0.2.exe"
```

El resultado tiene que ser:

```
FE949AAF790018B7731173E94C05E523EF055CF65B1BA812A1AFF0CC7072BFCF
```

## Notas

- Tus inversiones se guardan solo en tu PC. Hacé copias con el botón **Exportar** y recuperalas con **Importar**.
- El PDF sirve para leer o imprimir. No reemplaza la copia de seguridad.
- Las cotizaciones pueden tener demora. Verificá los precios antes de operar.
- Las ganancias no incluyen comisiones ni impuestos.

---

Creado por [Angel Lopez](https://angellopez64.github.io/AGL/)
