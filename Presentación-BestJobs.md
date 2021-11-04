

**1. Inicio de la aplicación:**

Se usa el inicializador _create-react-app_ para crear la aplicación de forma rápida y sencilla 

**2. Librerías de la aplicación:**

	* `Axios` para realizar llamadas a la API externa
	* `React-router` para instaurar rutas internas de la aplicación

**3. Diseño básico:**

La página principal (App.js) tiene instaurados los componentes fijos y los que dependen de la ruta para ser renderizados. Así, componentes como NavBar o Footer están estáticos y siempre fijos en la página. En comparación con los componentes como Home o Oferta que dependen de la ruta actual para ser renderizados o no.

**4. Componentes funcionales de la aplicación**

   Existen dos componentes que tienen funcionalidad clave `<Oferta>` y `<HomeList>`

  En Oferta sencillamente se recogen los datos de la oferta a través de una llamada con Id a la api, el componente conoce el id correcto ya que en `<HomeList>` pasamos a través del componente `<Link>` de react router el Id de la oferta que el usuario ha seleccionado y que luego recogemos en `<Oferta >` a través de la función nativa `useParams()` de JavaScript. 
 
En `<HomeList>` obtenemos todas las ofertas y las renderizamos con una función map.
