## Agregado el template de Material Design:
* Agregado de una nueva adaptación de igual formato que la ya existente llamada celular.
```
var pageAdaptationMaterial = {
	"header-0":{"xpath":["none"],"pattern":"none"},
	"navigation-0":{"xpath":["none"],"pattern":"none"},
	"main-0":{"xpath":["none"],"pattern":"none"},
	"footer-0":{"xpath":["none"],"pattern":"none"}
};
```
* Modificación de las funciones openModalInsertElement y selectTemplate, para permitir seleccionar el nuevo template.

* Creación de la función selectMaterial, a partir de la correspondiente para la adaptación llamada celular, para permitir la selección del nuevo template.
```
function selectMaterial(isSelected){
	if (isSelected) {
		selectPatter();
	}
	else {
		$("#col22").append("<div id='div-templateTable'></div>");
	}
	$("#div-templateTable").css({"display": "inline-block", "margin-left": "30px", "margin-right": "30px", "text-align":"left", "vertical-align":"middle"});
	$("#div-templateTable").append("<div id='templateTable' class='contenedor-tabla'></div>");
	$("#templateTable").append("<div id='table-header-0' class='contenedor-fila' style='height:50px;' templateSelectable='header-0'>&nbsp;Header</div>");
    $("#templateTable").append("<div id='table-navigation-0' class='contenedor-fila' style='height:50px;' templateSelectable='navigation-0'>&nbsp;Navigation</div>");
	$("#templateTable").append("<div id='table-main-0' class='contenedor-fila' templateSelectable='main-0'>&nbsp;Main</div>");
	$("#templateTable").append("<div id='table-footer-0' class='contenedor-fila' style='height:50px;' templateSelectable='footer-0'>&nbsp;Footer</div>");

	$(".contenedor-tabla").css({"display":"table","border-style": "groove", "height": "250px", "width": "180px", "border-collapse": "collapse", "border-width": "1px"});
	selectTemplateCommon();
}
```
* Dentro de la función selectPatter se agrega la opción para seleccionar el patrón de adaptación que permite la navegación en este template.

* Creado de la función applyPattern4, a partir de la correspondiente al patrón "Menú" , para definir como se genera el patrón de adaptación mencionado.
```
function applyPattern4(xpath, divElement, iBody){
	if (xpath) {
		var dwrap = document.createElement("div");
		$(dwrap).html(xpath);
		var links = $(dwrap).find("a");
		$.each($(links), function(i, e){
			if (divElement[0].className == "mdl-mega-footer--bottom-section"){
				e.className += " android-link mdl-typography--font-light";
			} else if (divElement[0].className == "android-navigation mdl-navigation"){
				e.className += " mdl-navigation__link mdl-typography--text-uppercase";
			} else if (divElement[0].className == "mdl-navigation"){
				e.className += " mdl-navigation__link";
			}
			divElement.append($(e));
		});
	}
}
```
* Dentro de la función createPreviewIFrame se debería definir el formato del cuadro de previsualización para el nuevo template, pero se opta por utilizar el definido por defecto.

* Se define el código del template dentro de la función runPage:
  * Se modificó para agregar los scripts y el estilado necesario para los otros templates únicamente cuando la adaptación seleccionada corresponde a uno de ellos.
  * Se linkean los stylesheets de Material Design.
  * Se agrega el estilado propio del template.
  * Se define el codigo html, con los identificadores necesarios para poder incorporar los datos de la página a adaptar.
  * Se hace la importación de dichos datos, haciendo uso de la función importElement.
  * Se agrega la porción utilizada del script de Material Design, ya que no se podía importar el mismo completamente.

* Dentro de la función importElement, se agrega la opción para permitir la selección del nuevo patrón de adaptación.

