1. No olvidar asignación (es la misma para ambas) --> hecho
2. Modificar expresiones aritmeticas con int y real --> hecho
3. Hacer booleanas --> mirar foto
4. Cambiar prints en terminal

### importante: se ha modificado la diviosión ahora siempre va a dar real

COMENTARIOS QUE AÑADIR EN LAS ACCIONES 

	/*
	 * ACCION:   Genera una cuádrupla aritmética (binaria o unaria). Si es binaria y mezcla
	 *           ENTERO con REAL, emite primero una cuádrupla INTTOREAL para promocionar el entero.
	 * MODIFICA: 'ts' (añade variables temporales) y 'tcuad' (añade las cuádruplas generadas).
	 * SALIDA:   Índice en 'ts' de la variable temporal resultado, o -1 si ocurre algún error.
	 */
	static int generaOp (NombreDeOperadorT op, int a, int b, NombreDeTipoT tipo){
		if (b != -1){ // Comprobamos promoción de tipos solo en operaciones binarias
			NombreDeTipoT ta = ts.simbolos[a].tipo;
			NombreDeTipoT tb = ts.simbolos[b].tipo;
			if (ta == ENTERO && tb == REAL){
				a = generaOp(INTTOREAL, a, -1, REAL);
			}
			else if (ta == REAL && tb == ENTERO){
				b = generaOp(INTTOREAL, b, -1, REAL);
			}
			if (a == -1 || b == -1){
				return -1;
			}
		}

		// Creamos una variable temporal para almacenar el resultado y emitimos la cuádrupla
		int t = nuevaTemp(&ts);
		if (t == -1){
			return -1;
		}
		ts.simbolos[t].tipo = tipo;
		gen(&tcuad, op, a, b, t);	

		return t;	
	}

	/*
	 * ACCION:   Crea una variable temporal booleana y genera una cuádrupla de operación lógica.
	 * MODIFICA: 'ts' (inserta nueva temporal) y 'tcuad' (añade la cuádrupla).
	 * SALIDA:   Índice en 'ts' de la variable temporal creada, o -1 si falla.
	 */
	static int generaOpBooleano (NombreDeOperadorT op, int a, int b, NombreDeTipoT tipo) {
		int t = nuevaTemp(&ts);
		if (t == -1){
			return -1;
		}
		ts.simbolos[t].tipo = tipo;
		gen(&tcuad, op, a, b, t);

		return t;
	}

	/*
	 * ACCION:   Comprueba si un tipo de dato es numérico (ENTERO o REAL).
	 * MODIFICA: Nada.
	 * SALIDA:   true si es ENTERO o REAL; false en caso contrario.
	 */
	static bool esNumerico (int t){
		return t == ENTERO || t == REAL;
	}

	/*
	 * ACCION:   Selecciona el código de operador adecuado (entero o real) según el tipo de la expresión.
	 * MODIFICA: Nada.
	 * SALIDA:   'opReal' si tipo == REAL; 'opInt' en caso contrario.
	 */
	static NombreDeOperadorT opSegunTipo (NombreDeOperadorT opInt, NombreDeOperadorT opReal, int tipo){
		return (tipo == REAL) ? opReal : opInt;
	}

	/*
	 * ACCION:   Valida que dos operandos sean numéricos y determina el tipo resultante de operar con ellos.
	 * MODIFICA: Nada (imprime mensaje por stderr si hay error de tipos).
	 * SALIDA:   REAL si alguno es REAL; ENTERO si ambos son ENTERO; -1 si alguno no es numérico.
	 */
	static int tipoAritmetico (int t1, int t2){
		if (!esNumerico(t1) || !esNumerico(t2)){
			fprintf(stderr, "Error semantico: los operandos de una expresion aritmetica deben ser entero o real\n");
			return -1;
		}
		if (t1 == REAL || t2 == REAL){
			return REAL;
		}
		return ENTERO;
	}

	/*
	 * ACCION:   Convierte un literal a cadena, lo inserta en la tabla de símbolos y recupera su posición.
	 * MODIFICA: 'ts' (registra el literal como símbolo si no existía).
	 * SALIDA:   Índice del literal en 'ts', o -1 si el tipo no está soportado o falla la inserción.
	 */
	static int lugarLiteral (LiteralT l) {
		char buf[64];
		switch(l.tipoDelValor){
			case ENTERO:
				snprintf(buf, sizeof(buf), "%d", l.valor.valorEntero);
				break;
			case REAL:
				snprintf(buf, sizeof(buf), "%f", l.valor.valorReal);
				break;
			case BOOLEANO:
				snprintf(buf, sizeof(buf), "%s", l.valor.valorBooleano == VERDADERO ? "verdadero" : "falso");
				break;
			default:
				fprintf(stderr, "De momento solo estan los literales numericos en las expresiones.\n");
				return -1;
		}
		if (!insertarSimbolo(&ts, buf, l.tipoDelValor)){ 
			return -1;
		}
		return buscarSimbolo(&ts, buf);
	}
%}


/*
 * ACCION:   Wrapper léxico sobre yylex(). Si Flex reconoce un identificador que está registrado
 *           como BOOLEANO en la tabla de símbolos, sustituye el token por identificadorTK_b.
 * MODIFICA: Nada (consulta 'ts' y 'yylval.cadena').
 * SALIDA:   El código de token original de Flex, o 'identificadorTK_b' si es variable booleana.
 */
#undef yylex
static int yylexB(void){
	int t = yylex();
	if (t == identificadorTK){
		int p = buscarSimbolo(&ts, yylval.cadena);
		if (p != -1 && ts.simbolos[p].tipo == BOOLEANO){
			return identificadorTK_b;
		}
	}
	return t;
}
