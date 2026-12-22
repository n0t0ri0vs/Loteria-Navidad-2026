# 🎄 Mis décimos · Lotería de Navidad 2026

Comprobador móvil para el Sorteo Extraordinario del 22 de diciembre. Metes tus décimos, la página consulta los resultados cada 2 minutos y te dice cuánto te ha tocado.

**➡️ [Abrir la aplicación](https://n0t0ri0vs.github.io/Loteria-Navidad-2026/)** · Versión 1.3

## Funciones

- Décimos enteros o compartidos (indicando tu parte en euros)
- Premio bruto por décimo y total
- Premios mayores según van saliendo
- Aviso en pantalla, sonido y vibración mientras la página está abierta
- Opción para mantener la pantalla encendida

## Uso

1. Abre la aplicación en el móvil.
2. Pulsa **Activar sonido y avisos**.
3. Añade tus décimos y deja la página en primer plano.

## Premios por décimo (20 €)

| Premio | Importe bruto |
|---|---|
| Gordo / segundo / tercero | 400.000 € / 125.000 € / 50.000 € |
| Cuartos (2) / quintos (8) | 20.000 € / 6.000 € |
| Aproximaciones al 1º / 2º / 3º | 2.000 € / 1.250 € / 960 € |
| Pedrea | 100 € |
| Centenas del 1º, 2º, 3º y 4º | 100 € |
| Dos últimas cifras del 1º, 2º y 3º | 100 € |
| Reintegro (última cifra del Gordo) | 20 € |

## Cómo funciona

```mermaid
flowchart LR
  R[RTVE] --> A[JSON de terceros]
  A -- "descarga cada 2 min" --> P[Página en tu móvil]
  P <--> L[(localStorage)]
```

Es una página estática: sin servidor propio, sin cuentas y sin analítica.

## Privacidad

Tus números se guardan solo en tu navegador y no se envían a ningún sitio: la página descarga la lista completa de premios y compara en local. GitHub, el proveedor de datos y Wikimedia (fotos) reciben tu dirección IP, como en cualquier visita web.

## Seguridad

| Control | Qué evita |
|---|---|
| Content Security Policy con hash de script y estilos | Ejecución de código inyectado y envío de datos a otros dominios |
| Validación estricta de la fuente de datos | Importes imposibles o datos mal formados |
| Validación de lo guardado en el navegador | Bloqueo de la página o premios imposibles por datos manipulados |
| Texto insertado siempre como texto, nunca como HTML | XSS |
| Bloqueo de ejecución dentro de un iframe | Clickjacking |
| Sin scripts ni tipografías de terceros | Riesgo de cadena de suministro |

### Riesgos que permanecen

- La fuente de datos es de un tercero. Un dato falso pero verosímil no se puede detectar: contrasta siempre con la lista oficial.
- Todas las páginas de una misma cuenta en `github.io` comparten origen y, por tanto, almacenamiento.
- GitHub Pages no permite cabeceras HTTP, así que no hay `frame-ancestors`; la protección ante iframes depende de JavaScript.
- Quien controle la cuenta de GitHub controla la página.

## Limitaciones

- Información **no oficial**. El único documento válido es la lista de [Loterías y Apuestas del Estado](https://www.loteriasyapuestas.es/es/loteria-nacional).
- La fuente puede retrasarse y no publica nada hasta que sale el primer premio grande.
- Los avisos no funcionan con la página cerrada.
- Los importes no descuentan impuestos.

## Créditos

- Datos: [pclemente/NumerosLoteriaNavidad](https://github.com/pclemente/NumerosLoteriaNavidad), a partir de RTVE
- Fotos: Wikimedia Commons. Árbol de luces, CarlosVdeHabsburgo (CC BY-SA 4.0); árbol, Carlos Teixidor Cadenas (CC BY-SA 4.0)
- Tipografía: Playfair Display (SIL Open Font License)
