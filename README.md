# Arquitecturas web de tres capas y MVC con Struts, Spring y Java

🔗 **Documento relacionado:**
[Arquitecturas de tres capas y MVC con Struts, Spring y Java](https://stahe.github.io/es-java-web3tier-mars-2005/)

---

## 📘 Introducción

Este repositorio reúne el contenido de dos artículos publicados entre marzo y julio de 2005 en Developpez.com.
En ellos se exploran las arquitecturas web Java mediante un enfoque didáctico y paso a paso:

1. **Spring IoC**
   Una introducción a la **inversión de control (IoC)**, también conocida como **inyección de dependencias (DI)**, utilizando el marco Spring.

2. **Tres ejemplos de arquitecturas web de tres capas**
   Presentación de una aplicación web simplificada para gestionar compras en línea, implementada utilizando una arquitectura **MVC (Modelo-Vista-Controlador)** y presentada en tres variantes técnicas.

---

## 🏗️ Arquitecturas tratadas

La aplicación de ejemplo está estructurada según una arquitectura **de tres capas**:

* **Capa de vista**
* **Capa de lógica de negocio**
* **Capa de acceso a datos**

El modelo **MVC** se implementa de tres formas diferentes:

### 1️⃣ Servlet + JSP

* Un **servlet controlador**
* **Páginas JSP** para las vistas
* Arquitectura MVC manual

### 2️⃣ Struts

* Implementación MVC basada en el marco **Struts**
* Control centralizado a través de `ActionServlet`
* Mapeo declarativo de acciones

### 3️⃣ Spring MVC

* Uso del marco **Spring MVC**
* Integración con el contenedor IoC de Spring
* Configuración orientada a la inyección de dependencias

---

## 🎯 Objetivos de aprendizaje

* Comprender el principio de la **arquitectura de tres capas**
* Dominar el **modelo MVC en un entorno web Java**
* Descubrir la **inversión de control (IoC)** y la inyección de dependencias
* Comparar diferentes enfoques para la implementación de MVC
* Comprender las ventajas de los marcos de trabajo frente a una implementación manual

---

## 🧩 Tecnologías utilizadas

* Java
* Servlets
* JSP
* Struts
* Spring Framework
* Spring MVC

---

## 📚 Destinatarios

Este material está dirigido a:

* Desarrolladores de Java que deseen comprender las arquitecturas web tradicionales
* Cualquier persona que desee comparar el MVC «manual» y el MVC basado en marcos

---

## 🏷️ Contexto histórico

Estos artículos datan de 2005 y reflejan el estado de las prácticas web en Java en aquel momento.

Serge Tahé, marzo de 2005