## ## # * app-routing.module: 
{
path = ‘ auth ’ ,  —> La carpeta on es troba modul, routing.module, fills…
`loadChildren: () => import('./auth/auth.module').then( m => m.AuthModule )`   —> * importa: 1er la path i Es carrega el mòdul * És una promesa i es carrega amb funció fletxa
És una sintàxis rara però és així. La lectura és algo com:
1.- Quan algú entra al path auth —> path = ‘ auth ’ ,
2.- Carga els seus fills  —>  loadChildren:
3.- Aquests fills vindran del producte de auth.module. que es cargen en memòria. —> () => import('./auth/auth.module')
4.- Com és una promesa, llavors, el mòdul que ha de tornar és el auth.module  —> .then( m => m.AuthModule )

* auth-routing.module: —> On es crearan les rutes filles.
{
path: '',
component: ‘HomeComponent’,  —> És la ruta pare. On s’hi afegirà un altre <router-outlet>
    children: [
      {
        path: 'login',
        component: LoginComponent
      }, etc…

En imports,  simplement és el forChild en comptes del forRoot
imports: [
    RouterModule.forChild ( routes )
