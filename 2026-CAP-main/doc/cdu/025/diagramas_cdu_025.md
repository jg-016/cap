# CDU-025 — Códigos dos diagramas

Os códigos abaixo descrevem a interação e as classes de projeto propostas para o
[CDU-025](cdu_025.md). Eles podem ser copiados diretamente para um renderizador PlantUML.

## Diagrama de sequência

```plantuml
@startuml diagrama_interacoes_cdu_025
title CDU-025 - Alterar permissão de participante de turma

skinparam maxMessageSize 220

actor "Estudante administrador" as Admin
boundary "turma.html\npainel_membros.html" as Tela
control "turmas.views.alterar_permissao_participante" as View
entity Turma
entity MembroDeTurma
entity MembroDeCalendario

Admin -> Tela : acessa a aba "Membros"
Tela -> View : GET /turmas/<turma_id>
View -> Turma : buscar turma
Turma --> View : turma
View -> MembroDeTurma : verificar vínculo administrador do ator
MembroDeTurma --> View : ator autorizado
View -> MembroDeTurma : listar participantes da turma
MembroDeTurma --> View : participantes
View --> Tela : renderizar líderes e colegas

Admin -> Tela : seleciona promover ou rebaixar participante
Tela --> Admin : exibe confirmação da alteração

alt ator cancela
    Admin -> Tela : confirma o cancelamento
    Tela --> Admin : fechar confirmação e manter permissões
else ator confirma
    Admin -> Tela : confirma a alteração
    Tela -> View : POST /turmas/<turma_id>/participantes/<usuario_id>/permissao
    View -> Turma : buscar turma
    Turma --> View : turma
    View -> MembroDeTurma : verificar novamente vínculo administrador do ator
    MembroDeTurma --> View : resultado da autorização
    View -> MembroDeTurma : buscar vínculo do participante
    MembroDeTurma --> View : vínculo do participante

    alt ator não é administrador
        View --> Admin : negar operação; manter permissões
    else participante não pertence à turma
        View --> Admin : responder participante não encontrado
    else alvo é o próprio ator
        View --> Admin : negar alteração própria
    else rebaixamento do último administrador
        View --> Admin : negar; manter pelo menos um administrador
    else permissão já está no estado solicitado
        View --> Admin : informar que não houve alteração
    else alteração válida
        group operação atômica
            View -> MembroDeTurma : alterar eh_admin do participante na turma
            MembroDeTurma --> View : vínculo atualizado
            View -> MembroDeCalendario : atualizar eh_admin nos calendários associados
            MembroDeCalendario --> View : vínculos sincronizados
        end
        View --> Tela : redirecionar à turma com confirmação de sucesso
        View -> MembroDeTurma : listar participantes atualizados
        MembroDeTurma --> View : líderes e colegas atualizados
        View --> Tela : renderizar aba Membros atualizada
    end
end

@enduml
```

## Diagrama de classes de projeto

```plantuml
@startuml diagrama_classes_projeto_cdu_025
title CDU-025 - Classes de projeto

skinparam classAttributeIconSize 0
hide empty members

class "turma.html\npainel_membros.html\nconfirmação de permissão" as Tela <<boundary>>

class "turmas.views" as Views <<control>> {
    +turma(request, id)
    +alterar_permissao_participante(request, turma_id, usuario_id)
}

class Turma <<entity>> {
    {field} +id
    {field} +nome: CharField(100)
}

class MembroDeTurma <<entity>> {
    {field} +id
    {field} +eh_admin: BooleanField
    {field} +numero_paleta: PositiveIntegerField
    {field} +usuario: ForeignKey(Usuario)
    {field} +turma: ForeignKey(Turma)
    +save()
}

class Calendario <<entity>> {
    {field} +id
    {field} +nome: CharField(100)
    {field} +turma: ForeignKey(Turma)
}

class MembroDeCalendario <<entity>> {
    {field} +id
    {field} +eh_admin: BooleanField
    {field} +numero_paleta: PositiveIntegerField
    {field} +usuario: ForeignKey(Usuario)
    {field} +calendario: ForeignKey(Calendario)
    +save()
}

class Usuario <<entity>> {
    {field} +id
    {field} +nome_completo: CharField(100)
    {field} +email: EmailField
}

Tela ..> Views : exibir participantes e enviar POST
Views ..> Turma : buscar turma
Views ..> MembroDeTurma : autorizar e alterar a permissão
Views ..> Calendario : obter calendários associados
Views ..> MembroDeCalendario : sincronizar eh_admin

Turma "1" -- "0..*" MembroDeTurma
Usuario "1" -- "0..*" MembroDeTurma
Turma "1" -- "0..*" Calendario
Calendario "1" -- "0..*" MembroDeCalendario
Usuario "1" -- "0..*" MembroDeCalendario

note bottom of Views
  Toda a alteração da permissão na turma
  e nos calendários da turma deve ser
  realizada em uma única transação.
end note

@enduml
```
