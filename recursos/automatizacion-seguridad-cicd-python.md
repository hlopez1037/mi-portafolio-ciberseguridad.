# 🛡️ DevSecOps: Automatización de Seguridad en Pipelines CI/CD con Python

## 📋 Resumen Ejecutivo
En el desarrollo moderno de software, **DevSecOps** integra los controles de seguridad directamente dentro de los pipelines de **Integración Continua y Entrega/Despliegue Continuo (CI/CD)**. En lugar de auditar el código al final del ciclo de vida, **Python** permite automatizar pruebas de seguridad, verificar el cumplimiento normativo y bloquear despliegues vulnerables de forma temprana (*Shift-Left Security*), garantizando velocidad, consistencia y trazabilidad.

**Conceptos Clave:**
* **DevSecOps:** Integración de Desarrollo, Seguridad y Operaciones como responsabilidad compartida desde el diseño.
* **Policy as Code (Política como Código):** Reglas automatizadas en Python que evalúan el cumplimiento y detienen lanzamientos si se superan umbrales de riesgo.
* **Orquestación vía API:** Conexión de scripts en Python con plataformas CI/CD (GitHub Actions, GitLab CI, Jenkins) y escáneres de seguridad.

---

## 🛠️ Controles de Seguridad Automatizados con Python

| Control / Etapa | Función en el Pipeline CI/CD | Implementación con Python |
|---|---|---|
| **SAST** *(Análisis Estático)* | Analiza el código fuente antes de compilar en busca de vulnerabilidades. | Ejecución de escáneres, lectura de reportes JSON y bloqueo del build (`sys.exit(1)`). |
| **DAST** *(Análisis Dinámico)* | Evalúa la aplicación en ejecución dentro de entornos de prueba (*staging*). | Automatización de pruebas HTTP, cabeceras de seguridad y consumo de APIs de escáneres. |
| **SCA** *(Composición de Software)* | Audita librerías de terceros y dependencias de código abierto (CVEs). | Validación automatizada de paquetes y filtrado por severidad (Crítica/Alta). |
| **Gestión de Secretos** | Evita la exposición de credenciales, llaves API o tokens en el repositorio. | Escaneo previo al *commit/push* con expresiones regulares (`re`) e integración con bóvedas (Vault). |
| **Cumplimiento y Políticas** | Verifica estándares de codificación segura e infraestructura como código (IaC). | Generación automática de reportes de auditoría y aplicación de *Policy as Code*. |

---

## 💻 Ejemplo Práctico: Gatekeeper de Seguridad para CI/CD (`cicd_security_gate.py`)

El siguiente script simula un control automatizado (*Security Gate*) que evalúa el código fuente y los resultados de auditoría antes de autorizar el despliegue a producción:

```python
"""
Script: Security Gate Automatizado para Pipelines CI/CD (DevSecOps)
Autor: [Tu Nombre]
Descripción: Evalúa archivos de configuración en busca de secretos expuestos
             y verifica el umbral de vulnerabilidades críticas antes del despliegue.
"""

import re
import sys

def auditar_secretos_en_codigo(ruta_archivo):
    """
    Escanea un archivo en busca de credenciales o llaves API codificadas (Hardcoded Secrets).
    """
    patrones_riesgo = [
        r"(api_key|secret_key|password|token)\s*=\s*['\"][A-Za-z0-9_\-]{10,}['\"]",
        r"AKIA[0-9A-Z]{16}"  # Patrón estándar de AWS Access Key ID
    ]
    
    try:
        with open(ruta_archivo, "r", encoding="utf-8") as archivo:
            contenido = archivo.read()
            
        for patron in patrones_riesgo:
            if re.search(patron, contenido, re.IGNORECASE):
                print(f"[FALLO DE SEGURIDAD] Posible secreto expuesto detectado en: {ruta_archivo}")
                return False
                
        print(f"[OK] Sin secretos expuestos en: {ruta_archivo}")
        return True
    except FileNotFoundError:
        print(f"[ERROR] No se encontró el archivo objetivo: {ruta_archivo}")
        return False

def evaluar_politica_vulnerabilidades(criticas, altas, max_altas_permitidas=2):
    """
    Aplica 'Policy as Code': bloquea el pipeline si existen vulnerabilidades críticas
    o si las altas superan el umbral definido por el equipo de GRC/Seguridad.
    """
    print(f"[AUDITORÍA SCA/SAST] Vulnerabilidades -> Críticas: {criticas} | Altas: {altas}")
    
    if criticas > 0:
        print("[BLOQUEADO] Política violada: No se permiten vulnerabilidades CRÍTICAS en producción.")
        return False
    if altas > max_altas_permitidas:
        print(f"[BLOQUEADO] Política violada: Se excedió el límite de {max_altas_permitidas} vulnerabilidades ALTAS.")
        return False
        
    print("[OK] El artefacto cumple con las políticas de seguridad de la organización.")
    return True

if __name__ == "__main__":
    print("=== EJECUTANDO CONTROLES DE SEGURIDAD EN PIPELINE CI/CD ===\n")
    
    # Simulación de controles en etapa de Integración Continua (CI)
    estado_secretos = auditar_secretos_en_codigo("app_config.py")
    estado_politicas = evaluar_politica_vulnerabilidades(criticas=0, altas=1)
    
    # Si algún control falla, el script termina con código 1 para detener el despliegue (CD)
    if not (estado_secretos and estado_politicas):
        print("\n[RESULTADO FINAL] Pipeline DETENIDO por incumplimiento de controles de seguridad.")
        sys.exit(1)
        
    print("\n[RESULTADO FINAL] Controles superados. Autorizado para despliegue.")
    sys.exit(0)
```

---

## 🛡️ Valor para Auditoría de TI y Operaciones (GRC / SOC)
* **Detección Temprana (*Shift-Left*):** Reduce el costo y el impacto operacional al corregir fallos antes de que lleguen a producción.
* **Evidencia Continua de Cumplimiento:** Cada ejecución del pipeline genera registros auditables que demuestran el cumplimiento de políticas de desarrollo seguro.
* **Eliminación de Error Humano:** Estandariza las revisiones de seguridad en cada versión publicada sin frenar la agilidad del negocio.
