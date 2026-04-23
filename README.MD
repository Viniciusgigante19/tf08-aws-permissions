# TF08 - Relatório da Caça ao Tesouro na AWS

## Aluno
- **Nome:** Vinicius Gigante de Oliveira
- **RA:** [6324558]

---

## Evidências das Missões

### Missão 1: Explorando Zonas de Disponibilidade
*Screenshot mostrando as Zonas de Disponibilidade de São Paulo (sa-east-1):*

![Evidência Missão 1](dashboard_ec2.png)

---

### Missão 2: Grupo "Desenvolvedores" com `PowerUserAccess`
*Screenshot do grupo IAM com a política de Power User anexada:*

![Evidência Missão 2](group_and_permission.png)

---

### Missão 3: O JSON da Política de Administrador
*Este é o `Statement` da política `AdministratorAccess` que concede poder total:*

![Evidência Missão 3](json_permissions.png)

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "*",
            "Resource": "*"
        }
    ]
}
```

### Missão 4: Simulação de Política IAM (Teste de Segurança)

* Teste realizado no simulador de políticas para validar a restrição do grupo Desenvolvedores.*

Ao simular a ação `CreateUser` para o usuário **Gigante**, o resultado foi **Implicitly Denied**. Isso prova que, embora o usuário possua a política `PowerUserAccess`, ele está corretamente impedido de criar novos usuários no IAM, respeitando o princípio do privilégio mínimo.

![Evidência Missão 4](permission_denied.png)