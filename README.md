# Go Load Balancer

**Frank D** · Go backend y Cloud/DevOps | Construyendo un load balancer desde cero | Infra, redes y automatización

Aprendiendo **Go** para trabajar en **Cloud / DevOps**. Construyo herramientas de infraestructura desde cero y documento mi progreso aquí.

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/github/followers/f-duke?style=for-the-badge&logo=github" alt="Seguidores" />
</p>

## 🎯 Objetivo

Trabajar como ingeniero Cloud / DevOps / SRE, escribiendo automatización e infraestructura en Go.

## 📚 Ruta de aprendizaje

- [x] Go básico (variables, slices, maps, structs)
- [x] Servidor HTTP básico en Go
- [x] Balanceo round robin con `sync.Mutex`
- [ ] Go intermedio (interfaces, errores, goroutines)
- [ ] Docker
- [ ] GitHub Actions (CI/CD)
- [ ] Kubernetes (kind / minikube)
- [ ] Nube (AWS) y Terraform

## 🛠️ Proyectos en curso

<details>
<summary><b>go-loadbalancer</b> · Go</summary>

<br/>

Balanceador de carga en Go que reparte las peticiones por turnos (round robin) entre dos backends. La configuración se lee de variables de entorno: `LB_PORT`, `BACKEND1_URL` y `BACKEND2_URL`.

Próximo: ruta `/health`, verificación de backends y soporte para más de dos backends.

<img src="https://img.shields.io/github/last-commit/f-duke/go-loadbalancer?style=flat-square" alt="Último commit" />
<img src="https://img.shields.io/github/stars/f-duke/go-loadbalancer?style=flat-square" alt="Stars" />

[Ver repositorio](https://github.com/f-duke/go-loadbalancer)

</details>

## 📬 Contacto

[GitHub](https://github.com/f-duke)
