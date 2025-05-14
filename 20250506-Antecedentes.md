### Recepción del correo solicitando la cotización
<img width="858" alt="Screenshot 2025-05-10 at 1 58 18 AM" src="https://github.com/user-attachments/assets/3498d9db-5e7e-48bb-8806-3d1c8e23046d" />

### Ajunto el archivo recibido
[Sistema de Seguimiento de Pagos v2-1.pdf](https://github.com/user-attachments/files/20136477/Sistema.de.Seguimiento.de.Pagos.v2-1.pdf)

Estimado Ricardo
 
A continuación respondo las dudas que nos consultaban sobre el proyecto:
 
Confirmar que la app será solo página web y no app móvil
Respuesta NS: Correcto, solo será página web pero hay algunas funciones (REQ.12, REQ.13 y REQ.14) que se necesitan que sean responsive para que los usuarios puedan ejecutarlas desde su celular.
 
Documentación del servicio web de abono a cuenta BNB
Respuesta NS: A continuación les paso la documentación del servicio
Documentación : https://abonos.testnacionalseguros.com/swagger/index.html
URL : https://abonos.testnacionalseguros.com/
Se adjunta el diccionario de datos del servicio
 
La línea gráfica del software, entendemos que tiene q seguir los colores y logos de Nacional seguros. La duda es sobre si hay más requerimientos específicos?
Respuesta NS: No hay requerimientos específicos para la parte gráfica, inicialmente con utilizar los colores corporativos es suficiente
 
Por qué un pago puede pasar directo a autorización gerencial sin pasar por autorización operativa?
Respuesta NS: Hay “Conceptos de pago” donde la autorización operativa ya viene realizada por otra vía, en este sentido, si se hace la autorización operativa en este sistema, se duplicaría la actividad.
 
No entendemos por qué acá dice que el workflow de aprobación gerencial se activa luego de que pasa por tesorería, si entendemos que llegaría la solicitud de pago, luego se aprueba en el workflow de aprobación operativo y cuanto este se completa pasamos al workflow de aprobación gerencial, cuando gerencia confirma recién pasa a tesorería y crean los archivos y se realiza la llamada a las api del BNB
Respuesta NS: Es correcto lo que indican, había un error en el documento. De la aprobación operativa va a aprobación gerencial y de ahí a tesorería.
 
Los workflow serán configurados para cada solicitud individual o se configuraran por concepto de pago o algún tipo de agrupación así no se hace todo el trabajo de registro de los confirmadores para cada solicitud de pago?
Respuesta NS: Los workflows se configuran por “Concepto de pago”, Cada concepto de pago tiene sus workflows asociados.

1. Confirmar que la app será solo página web y no app móvil.
2. Documentación del servicio web de abono a cuenta BNB
3. La línea gráfica del software, entendemos que tiene q seguir los colores y logos de Nacional seguros. La duda es sobre si hay más requerimientos específicos?
4.  Por que un pago puede pasar directo a autorizacion gerencial sin pasar por autorización operativa? 



![WhatsApp Image 2025-05-12 at 8 39 15 PM (2)](https://github.com/user-attachments/assets/774f49f9-991f-4386-ba0c-3bb2c6435eb6)

![WhatsApp Image 2025-05-12 at 8 39 15 PM (1)](https://github.com/user-attachments/assets/82c8605a-ed1d-43bb-8819-6b3776fc4658)
![WhatsApp Image 2025-05-12 at 8 39 15 PM](https://github.com/user-attachments/assets/5e06924f-9833-4a06-8819-97344d7dd2fe)
![WhatsApp Image 2025-05-12 at 8 39 14 PM (1)](https://github.com/user-attachments/assets/e45e5806-903a-45bc-ad20-d093c23148cf)
![WhatsApp Image 2025-05-12 at 8 39 14 PM](https://github.com/user-attachments/assets/9bd0e1fb-1b55-4304-b85b-166c05f9ec65)

y otra duda mas, los workflow serán configurados para cada solicitud individual o se configuraran por concepto de pago o algún tipo de agrupación así no se hace todo el trabajo de registro de los confirmadores para cada solicitud de pago?

[Sistema de Seguimiento de Pagos v2-2.pdf](https://github.com/user-attachments/files/20179516/Sistema.de.Seguimiento.de.Pagos.v2-2.pdf)

[Diccionario datos-Abono automático.xlsx](https://github.com/user-attachments/files/20179518/Diccionario.datos-Abono.automatico.xlsx)

