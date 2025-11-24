<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Eliminación de cuenta - Trujillo Seguro</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body {
            font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
            margin: 0;
            padding: 0;
            background: #f5f5f5;
            color: #333;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 24px 16px 48px;
        }
        h1 {
            font-size: 1.8rem;
            margin-bottom: 8px;
            color: #222;
        }
        h2 {
            font-size: 1.3rem;
            margin-top: 24px;
            margin-bottom: 8px;
        }
        p {
            line-height: 1.6;
            margin: 8px 0;
        }
        ol, ul {
            margin: 8px 0 8px 20px;
            line-height: 1.6;
        }
        .card {
            background: #ffffff;
            border-radius: 12px;
            padding: 24px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.06);
        }
        .app-name {
            font-weight: 600;
        }
        .highlight {
            font-weight: 600;
        }
        .contact {
            margin-top: 16px;
            padding-top: 8px;
            border-top: 1px solid #e0e0e0;
            font-size: 0.9rem;
            color: #555;
        }
        .last-update {
            margin-top: 8px;
            font-size: 0.85rem;
            color: #777;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <h1>Eliminación de cuenta</h1>
            <p class="app-name">Aplicación: <span class="highlight">Trujillo Seguro</span></p>

            <h2>¿Cómo borrar tu cuenta desde la app?</h2>
            <p>
                Si deseas borrar tu cuenta y los datos asociados a ella, puedes hacerlo directamente
                desde la aplicación siguiendo estos pasos:
            </p>
            <ol>
                <li>Abre la app <span class="highlight">Trujillo Seguro</span> en tu dispositivo.</li>
                <li>Ve a la pestaña <span class="highlight">Configuración</span>.</li>
                <li>Toca en <span class="highlight">Editar perfil y contacto</span>.</li>
                <li>Desplázate hacia abajo y selecciona el botón <span class="highlight">“Eliminar cuenta”</span>.</li>
                <li>Confirma la acción cuando aparezca el mensaje de confirmación.</li>
            </ol>

            <p>
                Una vez confirmada la eliminación, tu cuenta se borrará y ya no podrás acceder
                con esas credenciales.
            </p>

            <h2>¿Qué datos se eliminan?</h2>
            <p>Al usar la opción <span class="highlight">“Eliminar cuenta”</span>, se realiza lo siguiente:</p>
            <ul>
                <li>Se elimina tu cuenta de autenticación de Firebase (correo y contraseña de acceso).</li>
                <li>Se elimina tu registro principal en la colección <span class="highlight">“usuarios”</span> de Firebase Firestore, incluyendo por ejemplo:
                    <ul>
                        <li>Nombre completo</li>
                        <li>Teléfono de contacto</li>
                        <li>URL de la foto de perfil (si existe)</li>
                        <li>Otros datos de perfil almacenados en ese documento</li>
                    </ul>
                </li>
            </ul>

            <p>
                Es posible que algunos datos agregados de uso (por ejemplo, estadísticas o registros
                anónimos sin identificación personal) se mantengan para fines de seguridad o análisis,
                pero ya no estarán asociados a una cuenta identificable.
            </p>

            <h2>Si tienes problemas para eliminar tu cuenta</h2>
            <p>
                Si no puedes acceder a tu cuenta o la opción anterior no funciona correctamente,
                puedes solicitar la eliminación manual escribiendo a nuestro correo de soporte:
            </p>
            <p>
                <strong>Correo de soporte:</strong>
                <a href="mailto:pedrowhd@gmail.com">pedrowhd@gmail.com</a>
            </p>
            <p>
                En tu mensaje indica:
            </p>
            <ul>
                <li>Tu correo de inicio de sesión en la app.</li>
                <li>Nombre de la aplicación (<span class="highlight">Trujillo Seguro</span>).</li>
                <li>Que solicitas la eliminación completa de tu cuenta y datos asociados.</li>
            </ul>

            <p class="last-update">
                Última actualización de esta página: 23/11/2025
            </p>
        </div>
    </div>
</body>
</html>
