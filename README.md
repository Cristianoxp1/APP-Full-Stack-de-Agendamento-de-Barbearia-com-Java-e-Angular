# APP-Full-Stack-de-Agendamento-de-Barbearia-com-Java-e-Angular
Criando um APP Full Stack de Agendamento de Barbearia com Java e Angular
🚀 Backend Java – Sistema de Agendamento para Barbearia
✔ Tecnologias usadas

Java 17+

Spring Boot

Spring Data JPA

H2 / MySQL

Lombok

REST

JPA

📌 Estrutura do Projeto
src/main/java/com/barbearia
├── BarbeariaApplication.java
├── controller
│   └── AgendamentoController.java
├── model
│   ├── Agendamento.java
│   └── Cliente.java
├── repository
│   ├── AgendamentoRepository.java
│   └── ClienteRepository.java
└── service
    ├── AgendamentoService.java
    └── ClienteService.java

🧱 1. Classe Principal
package com.barbearia;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class BarbeariaApplication {

    public static void main(String[] args) {
        SpringApplication.run(BarbeariaApplication.class, args);
    }
}

👤 2. Model Cliente
package com.barbearia.model;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Data
public class Cliente {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nome;
    private String telefone;
}

🧾 3. Model Agendamento
package com.barbearia.model;

import jakarta.persistence.*;
import lombok.Data;
import java.time.LocalDateTime;

@Entity
@Data
public class Agendamento {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String servico;
    private LocalDateTime dataHora;

    @ManyToOne
    private Cliente cliente;
}

💾 4. Repositories
ClienteRepository
package com.barbearia.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import com.barbearia.model.Cliente;

public interface ClienteRepository extends JpaRepository<Cliente, Long> {}

AgendamentoRepository
package com.barbearia.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import com.barbearia.model.Agendamento;

public interface AgendamentoRepository extends JpaRepository<Agendamento, Long> {}

🧠 5. Services
ClienteService
package com.barbearia.service;

import org.springframework.stereotype.Service;
import com.barbearia.repository.ClienteRepository;
import com.barbearia.model.Cliente;
import java.util.List;

@Service
public class ClienteService {

    private final ClienteRepository repository;

    public ClienteService(ClienteRepository repository) {
        this.repository = repository;
    }

    public Cliente salvar(Cliente cliente) {
        return repository.save(cliente);
    }

    public List<Cliente> listar() {
        return repository.findAll();
    }
}

AgendamentoService
package com.barbearia.service;

import org.springframework.stereotype.Service;
import com.barbearia.repository.AgendamentoRepository;
import com.barbearia.model.Agendamento;
import java.util.List;

@Service
public class AgendamentoService {

    private final AgendamentoRepository repository;

    public AgendamentoService(AgendamentoRepository repository) {
        this.repository = repository;
    }

    public Agendamento salvar(Agendamento agendamento) {
        return repository.save(agendamento);
    }

    public List<Agendamento> listar() {
        return repository.findAll();
    }
}

🌐 6. Controllers REST
ClienteController
package com.barbearia.controller;

import org.springframework.web.bind.annotation.*;
import com.barbearia.model.Cliente;
import com.barbearia.service.ClienteService;
import java.util.List;

@RestController
@RequestMapping("/clientes")
@CrossOrigin("*")
public class ClienteController {

    private final ClienteService service;

    public ClienteController(ClienteService service) {
        this.service = service;
    }

    @PostMapping
    public Cliente cadastrar(@RequestBody Cliente cliente) {
        return service.salvar(cliente);
    }

    @GetMapping
    public List<Cliente> listar() {
        return service.listar();
    }
}

AgendamentoController
package com.barbearia.controller;

import org.springframework.web.bind.annotation.*;
import com.barbearia.model.Agendamento;
import com.barbearia.service.AgendamentoService;
import java.util.List;

@RestController
@RequestMapping("/agendamentos")
@CrossOrigin("*")
public class AgendamentoController {

    private final AgendamentoService service;

    public AgendamentoController(AgendamentoService service) {
        this.service = service;
    }

    @PostMapping
    public Agendamento cadastrar(@RequestBody Agendamento agendamento) {
        return service.salvar(agendamento);
    }

    @GetMapping
    public List<Agendamento> listar() {
        return service.listar();
    }
}

🗄 application.properties (H2)
spring.datasource.url=jdbc:h2:mem:barbearia
spring.datasource.driverClassName=org.h2.Driver
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true

📍 Endpoints disponíveis
Método	URL	Função
POST	/clientes	Cadastrar cliente
GET	/clientes	Listar clientes
POST	/agendamentos	Criar agendamento
GET	/agendamentos	Listar agendamentos
