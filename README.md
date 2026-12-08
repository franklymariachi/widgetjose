# 🛡️ El Inspector JOSÉ — Utilería JWT, JWS, JWE, JWK & ML-DSA (RFC 9964)

[![Live Demo](https://img.shields.io/badge/Demo_en_vivo-GitHub_Pages-10b981?style=flat-square&logo=github)](https://franklymariachi.github.io/widgetjose/)
[![Standard](https://img.shields.io/badge/IETF-RFC_9964_%7C_JOSE-2563eb?style=flat-square)](https://www.rfc-editor.org/rfc/rfc9964.html)
[![Zero-Server](https://img.shields.io/badge/Privacidad-100%25_Local_%2F_WebCrypto-0f172a?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto)
[![License: MIT](https://img.shields.io/badge/Licencia-MIT-64748b?style=flat-square)](#licencia-mit-y-exención-de-responsabilidad)

**El Inspector JOSÉ** es una utilería web interactiva y educativa diseñada para inspeccionar, decodificar, firmar, cifrar y auditar tokens y llaves de la familia **JOSE** (*JSON Object Signing and Encryption*), incorporando soporte informativo y comparativo para el estándar poscuántico **ML-DSA (RFC 9964)**.

🔗 **Demo desplegada en vivo:** [https://franklymariachi.github.io/widgetjose/](https://franklymariachi.github.io/widgetjose/)

---

## ✨ Capacidades Principales

Todo el procesamiento criptográfico ocurre **100% del lado del cliente** dentro del navegador del usuario (*Zero-Server*). Ningún token, llave privada o secreto abandona tu equipo.

### 1. 🔍 Inspector / Debugger de JWT y JWS
* **Decodificación instantánea:** Separa y formatea automáticamente las secciones `Header` y `Payload` de cualquier token compacto (`Header.Payload.Signature`) codificado en Base64URL con soporte UTF-8.
* **Auditoría de fechas (`iat`, `nbf`, `exp`):** Convierte timestamps Unix a fecha y hora local legible e indica visualmente si el token está **VIGENTE** o **EXPIRADO**.
* **Verificación criptográfica real en el navegador:** Valida firmas digitales contra llaves públicas o secretos compartidos:
  * **ECDSA (`ES256`, `ES384`, `ES512`)** y **RSA (`RS256`, `RS384`, `RS512`)** aceptando llaves públicas en formato **JWK** (`JSON Web Key`) o **PEM** (`-----BEGIN PUBLIC KEY-----`).
  * **HMAC (`HS256`, `HS384`, `HS512`)** mediante secreto simétrico en texto plano.
* **Detección de tokens poscuánticos (`ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`):** Audita la cabecera, el tamaño exacto en bytes de la firma y el formato de llave `AKP` (*Algorithm Key Pair*).

### 2. 🧪 Generador JWT & Laboratorio de Manipulación (*Tampering*)
* Genera un token JWT real firmado con **ECDSA P-256 (`ES256`)** directamente en el navegador.
* Permite editar en tiempo real el JSON del *Payload* para observar cómo cualquier modificación invalida inmediatamente la firma digital.
* Incluye envío directo con un clic hacia la pestaña del **Inspector** junto con su llave pública JWK correspondiente.

### 3. ✉️ Simulador de Sobre Sellado (JWE)
* Cifra mensajes confidenciales utilizando criptografía autenticada real **AES-256-GCM** (`alg: "dir"`, `enc: "A256GCM"`).
* Muestra la estructura compacta de 5 partes de un JWE (`Header..IV.Ciphertext.AuthTag`).
* Permite probar el descifrado tanto con la llave simétrica legítima como con una llave falsa para verificar el rechazo del *Authentication Tag*.

### 4. 🔑 El Llavero Oficial (JWK)
* Genera pares de llaves reales **ECDSA P-256** exportadas en formato estándar **JWK** (`RFC 7517`) listas para copiar.
* Presenta la estructura de referencia para llaves públicas poscuánticas bajo el nuevo tipo **`"kty": "AKP"`** definido en el **RFC 9964**.

### 5. 📘 Manual de Algoritmos (JWA & RFC 9964)
* Tabla comparativa de tamaños de llave pública, tamaño de firma y nivel de resistencia frente a computadoras cuánticas (algoritmo de Shor) entre algoritmos clásicos (`ES256`, `RS256`) y poscuánticos basados en retículos (`ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`).

### 6. 🌗 Interfaz Sobria y Adaptable
* Alternancia fluida entre **Modo Claro** y **Modo Oscuro** con persistencia en `localStorage`.
* Botones de copiado rápido al portapapeles para cabeceras, payloads y llaves JWK.

---

## 🛠️ Arquitectura y Stack Tecnológico

Aunque el proyecto está diseñado como una **aplicación monopágina autocontenida (`index.html`)** sin paso de compilación (*buildless*), se apoya en estándares web modernos:

* **Estructura y Lógica:** HTML5 Semántico + Vanilla JavaScript (ES2022+) encapsulado en `DOMContentLoaded`.
* **Framework CSS:** [Tailwind CSS](https://tailwindcss.com/) (vía Play CDN) con soporte nativo para modo oscuro basado en clases (`darkMode: 'class'`).
* **Motor Criptográfico:** [W3C Web Cryptography API (`window.crypto.subtle`)](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto) nativa del navegador para generación de llaves, firmas ECDSA/RSA/HMAC y cifrado AES-GCM sin dependencias criptográficas de terceros.
* **Despliegue:** Alojamiento estático en [GitHub Pages](https://pages.github.com/).

---

## 🚀 Despliegue y Uso Local

### En GitHub Pages
1. Clona o haz *fork* de este repositorio.
2. Asegúrate de que el archivo principal se llame `index.html` en la raíz del proyecto.
3. Ve a **Settings → Pages**, selecciona la rama `main` y la carpeta `/ (root)` y guarda los cambios.

### En entorno local
> **Nota importante:** Los navegadores modernos restringen el acceso a `window.crypto.subtle` cuando se abre un archivo directamente mediante el protocolo `file://`. Para utilizar todas las funciones criptográficas en local, sírvelo mediante HTTP en `localhost`:

```bash
# Usando Python 3
python3 -m http.server 8080

# O usando Node.js (npx)
npx serve .
```
Luego abre `http://localhost:8080` en tu navegador.

---

## 📚 Fuentes y Proyectos de Referencia

Este proyecto está basado en las siguientes especificaciones abiertas de la IETF, estándares del NIST e implementaciones de referencia del ecosistema web:

* **RFC 9964 — Use of ML-DSA in JOSE and COSE (Mayo 2026):**
  [https://www.rfc-editor.org/rfc/rfc9964.html](https://www.rfc-editor.org/rfc/rfc9964.html)
* **NIST FIPS 204 — Module-Lattice-Based Digital Signature Standard (ML-DSA):**
  [https://csrc.nist.gov/pubs/fips/204/final](https://csrc.nist.gov/pubs/fips/204/final)
* **RFC 7519 — JSON Web Token (JWT):**
  [https://www.rfc-editor.org/rfc/rfc7519](https://www.rfc-editor.org/rfc/rfc7519)
* **RFC 7515 — JSON Web Signature (JWS):**
  [https://www.rfc-editor.org/rfc/rfc7515](https://www.rfc-editor.org/rfc/rfc7515)
* **RFC 7516 — JSON Web Encryption (JWE):**
  [https://www.rfc-editor.org/rfc/rfc7516](https://www.rfc-editor.org/rfc/rfc7516)
* **RFC 7517 & RFC 7518 — JSON Web Key (JWK) & JSON Web Algorithms (JWA):**
  [https://www.rfc-editor.org/rfc/rfc7517](https://www.rfc-editor.org/rfc/rfc7517) | [https://www.rfc-editor.org/rfc/rfc7518](https://www.rfc-editor.org/rfc/rfc7518)
* **W3C Web Cryptography API (`SubtleCrypto`):**
  [https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto)
* **Librería de referencia `panva/jose` (JavaScript/TypeScript):**
  [https://github.com/panva/jose](https://github.com/panva/jose)
* **Tailwind CSS:**
  [https://tailwindcss.com/](https://tailwindcss.com/)

---

## ⚖️ Licencia MIT y Exención de Responsabilidad

Copyright (c) 2026 — **franklymariachi**

Se concede permiso, de forma gratuita, a cualquier persona que obtenga una copia de este software y de los archivos de documentación asociados (el «Software»), para utilizar el Software sin restricción, incluyendo sin limitación los derechos a usar, copiar, modificar, fusionar, publicar, distribuir, sublicenciar y/o vender copias del Software, bajo las condiciones de la **Licencia MIT**.

**Exención de Responsabilidad:**
Este código se distribuye con fines estrictamente educativos, de auditoría y demostrativos. El Software se proporciona **«tal cual»**, sin garantías de ningún tipo, expresas o implícitas, incluyendo pero no limitándose a garantías de comerciabilidad, idoneidad para un propósito particular y no infracción. En ningún caso los autores o titulares de los derechos de autor serán responsables por reclamos, daños directos, indirectos, incidentales, especiales, ejemplares o consecuentes, ni por perjuicios derivados del uso, mal uso o imposibilidad de uso de esta utilería en entornos productivos.
