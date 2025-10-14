Projeto desenvolvido com o objetivo de **aprender e praticar autenticação JWT**, **Spring Security**, e **CRUD básico** usando **Spring Boot 3**, **Java 21** e **PostgreSQL**.

---

## 🚀 Tecnologias Utilizadas

- **Java 21**
- **Spring Boot 3.5.6**
  - Spring Web
  - Spring Data JPA
  - Spring Security
- **JWT (JSON Web Token)** – `jjwt`
- **PostgreSQL**
- **Lombok**
- **Maven**

---
## 🧱 Estrutura do Projeto

```bash
```markdown


🧱 Estrutura do Projeto

```bash
src/
├── main/
│ ├── java/com/gabrieldev/learningspring/
│ │ ├── controller/ # Controladores REST (CRUD)
│ │ ├── service/ # Regras de negócio
│ │ ├── repository/ # Interfaces de acesso ao banco (JPA)
│ │ ├── model/ # Entidades JPA
│ │ └── security/ # Configurações e filtros JWT
│ └── resources/
│ ├── application.properties # Configurações do banco e JWT
│ └── static/ templates/ (opcional)
└── test/ # Testes unitários e de integração
```

🔐 Funcionalidades

Autenticação JWT com geração e validação de tokens

Spring Security configurado para proteger rotas

CRUD completo (Create, Read, Update, Delete) para entidades (ex.: User)

Camadas separadas seguindo boas práticas (Controller, Service, Repository)

Banco de dados PostgreSQL configurado via application.properties

⚙️ Configuração do Ambiente
1. Clone o repositório

```bash
git clone https://github.com/seuusuario/learning-spring.git

cd learning-spring
```

2. Configure o banco de dados (PostgreSQL)

Edite `src/main/resources/application.properties` com suas credenciais:

```properties
spring.application.name=learning-spring

spring.datasource.url=jdbc:postgresql://localhost:5432/seu_banco
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

JWT

jwt.secret=sua_chave_secreta
jwt.expiration=3600000
```

3. Executar a aplicação

```bash
mvn clean install
mvn spring-boot:run
```

A aplicação estará disponível em: `http://localhost:8080\`

▶️ Endpoints Principais

Observação: rotas autenticadas exigem header `Authorization: Bearer <token>`

Método	Endpoint	Descrição	Acesso
POST	/auth/register	Registra novo usuário	Público
POST	/auth/login	Faz login e retorna JWT	Público
GET	/users	Lista todos os usuários	Protegido
GET	/users/{id}	Busca usuário por ID	Protegido
PUT	/users/{id}	Atualiza usuário	Protegido
DELETE	/users/{id}	Exclui usuário	Protegido
📬 Exemplos de Requisições
Registro (POST /auth/register)

```http
POST /auth/register
Content-Type: application/json

{
"nome": "Gabriel",
"email": "gabriel@email.com
",
"senha": "1234"
}
```

Login (POST /auth/login)

```http
POST /auth/login
Content-Type: application/json

{
"email": "gabriel@email.com
",
"senha": "1234"
}
```

Resposta (exemplo):

```json
{
"token": "eyJhbGciOiJ...seu_token_aqui"
}
```

Listar usuários (GET /users)

```http
GET /users
Authorization: Bearer eyJhbGciOiJ...seu_token_aqui
```

🔧 Como o JWT é usado (resumo técnico)

Ao autenticar (`/auth/login`) o servidor valida credenciais e gera um JWT assinado usando `jwt.secret`.

O token contém informações essenciais (ex.: sub = userId, exp = expiration).

Em requests subsequentes, o cliente envia o token no header `Authorization`.

Um filtro de segurança verifica e valida o token, recupera o userId e seta o contexto de segurança (Spring Security).

Rotas protegidas verificam roles/authorities conforme configurado.

🧰 Dependências (trecho relevante do `pom.xml`)

```xml
<dependencies>
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-web</artifactId>
</dependency>

<dependency> <groupId>org.springframework.boot</groupId> <artifactId>spring-boot-starter-data-jpa</artifactId> </dependency> <dependency> <groupId>org.springframework.boot</groupId> <artifactId>spring-boot-starter-security</artifactId> </dependency> <dependency> <groupId>io.jsonwebtoken</groupId> <artifactId>jjwt-api</artifactId> <version>0.13.0</version> </dependency> <dependency> <groupId>io.jsonwebtoken</groupId> <artifactId>jjwt-impl</artifactId> <version>0.13.0</version> <scope>runtime</scope> </dependency> <dependency> <groupId>io.jsonwebtoken</groupId> <artifactId>jjwt-jackson</artifactId> <version>0.13.0</version> <scope>runtime</scope> </dependency> <dependency> <groupId>org.postgresql</groupId> <artifactId>postgresql</artifactId> <scope>runtime</scope> </dependency> <dependency> <groupId>org.projectlombok</groupId> <artifactId>lombok</artifactId> <optional>true</optional> </dependency> <dependency> <groupId>org.springframework.boot</groupId> <artifactId>spring-boot-starter-test</artifactId> <scope>test</scope> </dependency> </dependencies> \`\`\`
🧠 Aprendizados e notas

Usei a configuração moderna do Spring Security (sem WebSecurityConfigurerAdapter).

JWT implementado com jjwt (geração/validação + claims).

Separação de responsabilidade entre Controller, Service e Repository.

Para produção: não guarde jwt.secret em application.properties — use variáveis de ambiente / vault.

Ajuste jwt.expiration conforme necessidade; considere refresh tokens se preciso.

✅ Requisitos

Java 21 ou superior

Maven 3.8+

PostgreSQL 14+
