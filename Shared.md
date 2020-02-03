# @andes/shared

Contiene librería/funciones generales.

## [Server](https://github.com/andes/shared/blob/master/src/lib/server/server.service.ts)

Este servicio maneja las peticiones HTTP de la aplicación. Handlea errores y presenta el loader automático. 

- GET
- POST
- PATCH
- PUT
- DELETE


## Decoradores

### Cache

```typescript
@Cache()
public getUsuarios() {
    return this.server.get();
}

```

El decorador Cache, encapsula un método y la próxima instanciación del mismo, devolverá el último valor obtenido. Se le puede dar como paramétro el nombre de la __key__ a usar como identificador.

```typescript
@Cache({ key : 'id' })
public getUsuarios(params) {
    return this.server.get();
}

```

Así se podrá cachear cada request según el valor de `params[id]`. Si este no existe, se invocara el método. Si existe, se retornara el valor cacheado previamente.

Ejemplo de uso: [OrganizacionService](https://github.com/andes/app/blob/master/src/app/services/organizacion.service.ts#L66)



### Observe

Encapsula una variable como Observable y Observer, es decir crea un `BehaviorSubject` en el medio. Cada vez que se setea el valor de la variable internamente se ejecuta un `.next()` del Subject. Esto lo hace componible con pipelines de RxJS. Además, permite usar una variable con `[(ngModel)]`.

```typescript
@Observe searchText: string;
searchText$: Observable<string>;

ngOnInit() {
    this.searchText$.pipe(
        ...
    )
}
```

### Unsubscribe

El decorador Unsubscribe, se asegura de dessubescribir el último Observable antes de ejecutar de vuelta el método. Útil para llamadas HTTP que no queremos que se ejecuten dos veces seguidas.

Internamente, lleva control del valor devuelto en el último llamado al metodo. Si este es un Observable, lo termina antes de volver a ejecutar el método.

```typescript
@Unsubscribe()
public getUsuarios(params) {
    return this.server.get();
}

```

Ejmeplo de uso: El [buscador de SNOMED](https://github.com/andes/app/blob/master/src/app/components/snomed/snomed-buscar.component.ts#L50) en RUP.

## Pipes

- edad
- enumerar
- fecha
- fromNow
- hora
- html
- nombre
- pluralizar
- sexo

### Operadores RxJS

- [notNull](https://github.com/andes/shared/blob/master/src/lib/operators/index.ts#L4)

    _Filtra los valores que no sean nulos_

- [onlyNull](https://github.com/andes/shared/blob/master/src/lib/operators/index.ts#L8)

    _Deja pasar los varoles null unicamente_

- [mergeObject](https://github.com/andes/shared/blob/master/src/lib/operators/index.ts#L12)

    _Combina el último valor emitido en el stream, en el objeto acumulado._

- [asObject](https://github.com/andes/shared/blob/master/src/lib/operators/index.ts#L16)

    _Encapsula el valor emitido por el stream en un objeto. Requiere como paramétro el nombre de la __key__._

- [distincObject](https://github.com/andes/shared/blob/master/src/lib/operators/index.ts#L24)

    _Compara objetos y no deja pasar valores repetidos. El operador __distinctuntilchanged__ de RxJS no compara objetos internamente, solo por referencia._

- [cache](https://github.com/andes/shared/blob/master/src/lib/operators/index.ts#L23)

    _Cache el último valor emitido para no desencadenar varias requests al subscribirse._