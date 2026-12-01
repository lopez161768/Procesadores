# Practica-git-gpi-Lopez-Manevska

	static int generaOp (NombreDeOperadorT op, int a, int b, NombreDeTipoT tipo){
		// si se mezclan entero y real, el entero se convierte a real ANTES de operar
		if (b != -1){ // b == -1 es una operacion unaria: no hay nada que convertir
			NombreDeTipoT ta = ts.simbolos[a].tipo;
			NombreDeTipoT tb = ts.simbolos[b].tipo;
			if (ta == ENTERO && tb == REAL){
				a = generaOp(INT2REAL, a, -1, REAL);
			}
			else if (ta == REAL && tb == ENTERO){
				b = generaOp(INT2REAL, b, -1, REAL);
			}
			if (a == -1 || b == -1){
				return -1;
			}
		}

		int t = nuevaTemp(&ts);
		if (t == -1){
			return -1;
		}
		ts.simbolos[t].tipo = tipo;
		gen(&tcuad, op, a, b, t);
		return t;
	}
