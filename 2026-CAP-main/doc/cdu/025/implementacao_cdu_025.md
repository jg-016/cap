# Implementacao detalhada do CDU-025

Este documento registra a implementacao completa do caso de uso
**Alterar permissao de participante de turma** no projeto Django atual.

## 1. Resultado esperado

O estudante administrador consegue:

1. abrir o painel Membros;
2. promover um participante comum a administrador;
3. rebaixar outro administrador a participante comum;
4. confirmar ou cancelar a alteracao em um dialogo;
5. sincronizar `eh_admin` na turma e em todos os calendarios associados.

A alteracao nao pode ser feita por:

- membro comum da turma;
- o proprio usuario alvo;
- rebaixamento que deixaria a turma sem administradores;
- participante que nao pertence a turma;
- solicitacao com valor de permissao invalido.

As alteracoes sao transacionais. Se houver erro durante a transacao, o Django
faz rollback dos vinculos de turma e calendario.

## 2. Arquivos alterados

| Arquivo | Alteracao |
| --- | --- |
| `mysite/apps/turmas/views.py` | Adicionou a view `alterar_permissao_participante`. |
| `mysite/apps/turmas/urls.py` | Registrou a rota POST canonica e uma rota legada. |
| `mysite/apps/turmas/utils.py` | Incluiu `eh_admin` nos dados enviados ao painel de membros. |
| `mysite/apps/core/templates/core/painel_membros.html` | Adicionou botoes, formularios e dialogs de confirmacao. |
| `mysite/apps/core/static/core/css/painel_membros.css` | Adicionou estilos para o grupo de acoes. |
| `mysite/apps/turmas/tests.py` | Adicionou testes funcionais do CDU-025. |

## 3. Rota

Em `mysite/apps/turmas/urls.py`, adicione:

```python
path(
    '<int:turma_id>/participantes/<int:usuario_id>/permissao',
    views.alterar_permissao_participante,
    name='alterar_permissao_participante',
),
```

A URL completa fica no formato:

```text
/turmas/<turma_id>/participantes/<usuario_id>/permissao
```

O metodo deve ser POST. Uma rota curta legada tambem foi registrada:

```python
path(
    'alterar_permissao/<int:turma_id>/<int:usuario_id>',
    views.alterar_permissao_participante,
    name='alterar_permissao_participante_legacy',
),
```

Use a rota canonica nos links novos.

## 4. View completa

Em `mysite/apps/turmas/views.py`, importe `HttpResponseForbidden`:

```python
from django.http import HttpResponseForbidden
```

Adicione a seguinte view depois da funcao de remover participante:

```python
@login_required
@require_POST
def alterar_permissao_participante(request, turma_id, usuario_id):
    turma = get_object_or_404(Turma, id=turma_id)

    admin = MembroDeTurma.objects.filter(
        usuario=request.user,
        turma=turma,
        eh_admin=True,
    ).first()
    if not admin:
        return HttpResponseForbidden(
            'Somente administradores podem alterar permissoes nesta turma.'
        )

    if request.user.id == usuario_id:
        return HttpResponseForbidden(
            'Voce nao pode alterar sua propria permissao na turma.'
        )

    membro = get_object_or_404(
        MembroDeTurma,
        turma=turma,
        usuario_id=usuario_id,
    )

    eh_admin_solicitado = request.POST.get(
        'eh_admin',
        request.POST.get('permissao', request.POST.get('acao')),
    )
    valores_promocao = ('true', 'True', '1', 'promover', 'administrador')
    valores_rebaixamento = ('false', 'False', '0', 'rebaixar', 'comum')
    if eh_admin_solicitado not in valores_promocao + valores_rebaixamento:
        messages.error(request, 'Selecione uma alteracao de permissao valida.')
        return redirect('turma', turma.id)

    eh_admin_solicitado = eh_admin_solicitado in valores_promocao

    if membro.eh_admin == eh_admin_solicitado:
        estado = 'administrador' if eh_admin_solicitado else 'participante comum'
        messages.info(
            request,
            f'O participante ja e {estado}; nenhuma permissao foi alterada.',
        )
        return redirect('turma', turma.id)

    if membro.eh_admin and not eh_admin_solicitado:
        quantidade_administradores = MembroDeTurma.objects.filter(
            turma=turma,
            eh_admin=True,
        ).count()
        if quantidade_administradores <= 1:
            return HttpResponseForbidden(
                'Nao e possivel rebaixar o ultimo administrador da turma.'
            )

    with transaction.atomic():
        membro.eh_admin = eh_admin_solicitado
        membro.save(update_fields=['eh_admin'])

        for calendario in turma.calendarios.all():
            membro_calendario, criado = MembroDeCalendario.objects.get_or_create(
                usuario=membro.usuario,
                calendario=calendario,
                defaults={
                    'eh_admin': eh_admin_solicitado,
                    'numero_paleta': membro.numero_paleta,
                },
            )
            if not criado and membro_calendario.eh_admin != eh_admin_solicitado:
                membro_calendario.eh_admin = eh_admin_solicitado
                membro_calendario.save(update_fields=['eh_admin'])

    acao = (
        'promovido a administrador'
        if eh_admin_solicitado
        else 'rebaixado a participante comum'
    )
    messages.success(
        request,
        f'{membro.usuario.nome_completo} foi {acao}.',
    )
    return redirect('turma', turma.id)
```

### Ordem das verificacoes

Mantenha esta ordem para evitar alteracoes indevidas:

1. turma existe;
2. usuario autenticado;
3. ator e administrador da turma;
4. alvo nao e o proprio ator;
5. alvo pertence a turma;
6. valor recebido e valido;
7. estado solicitado difere do atual;
8. rebaixamento nao deixaria a turma sem administrador;
9. transacao atualiza turma e calendarios.

## 5. Dados do painel de membros

Em `mysite/apps/turmas/utils.py`, o dicionario de cada membro deve incluir
`eh_admin`:

```python
dados_membro = {
    'usuario_id': usuario.id,
    'nome': usuario.nome_completo,
    'email': usuario.email,
    'eh_admin': membro.eh_admin,
}
```

Isso nao exige mudanca no objeto `Turma` nem migração.

## 6. Interface de confirmacao

Em `mysite/apps/core/templates/core/painel_membros.html`, use o botao
Promover nos participantes comuns:

```html
<button
    type="button"
    class="membro__acao membro__acao--permissao"
    data-abrir-modal="modal-permissao-participante-{{ membro.usuario_id }}"
    aria-label="Promover participante {{ membro.nome }} a administrador"
>
    Promover
</button>
```

O formulario de promocao deve usar:

```html
<dialog class="modal-remover-participante modal-permissao-participante"
        id="modal-permissao-participante-{{ membro.usuario_id }}">
    <section class="modal-remover-participante__conteudo">
        <button type="button"
                class="modal-remover-participante__fechar"
                data-fechar-modal
                aria-label="Fechar">&times;</button>
        <h3>Promover participante?</h3>
        <p>
            Deseja alterar a permissao de
            <strong>{{ membro.nome }}</strong> para administrador?
        </p>
        <form method="post"
              action="{% url 'alterar_permissao_participante' turma.id membro.usuario_id %}">
            {% csrf_token %}
            <input type="hidden" name="eh_admin" value="true">
            <div class="modal-remover-participante__acoes">
                <button type="button" data-fechar-modal>Cancelar</button>
                <button type="submit"
                        class="modal-remover-participante__confirmar">
                    Promover
                </button>
            </div>
        </form>
    </section>
</dialog>
```

Use o botao Rebaixar nos lideres:

```html
<button
    type="button"
    class="membro__acao membro__acao--permissao"
    data-abrir-modal="modal-permissao-participante-{{ membro.usuario_id }}"
    aria-label="Rebaixar administrador {{ membro.nome }} para participante comum"
>
    Rebaixar
</button>
```

O formulario de rebaixamento deve usar `eh_admin=false`:

```html
<form method="post"
      action="{% url 'alterar_permissao_participante' turma.id membro.usuario_id %}">
    {% csrf_token %}
    <input type="hidden" name="eh_admin" value="false">
    <div class="modal-remover-participante__acoes">
        <button type="button" data-fechar-modal>Cancelar</button>
        <button type="submit"
                class="modal-remover-participante__confirmar">
            Rebaixar
        </button>
    </div>
</form>
```

Os botoes devem aparecer somente quando `pode_remover_participantes` for true,
ou seja, somente para administradores da turma. A view continua fazendo a
verificacao no servidor mesmo que os botoes sejam escondidos ou adulterados.

O JavaScript atual em
`mysite/apps/turmas/static/turmas/js/modal_participante_turma.js` ja trata
qualquer elemento `data-abrir-modal` dentro de `#painel-membros`, entao os
dialogs podem ser abertos sem JavaScript novo:

```javascript
const openButton = event.target.closest(
    '#painel-membros [data-abrir-modal]'
);
if (openButton) {
    document
        .getElementById(openButton.dataset.abrirModal)
        ?.showModal();
    return;
}
```

O botao `data-fechar-modal` fecha o dialogo, cancelando sem enviar o POST.

## 7. CSS

Em `mysite/apps/core/static/core/css/painel_membros.css`, adicione:

```css
.membro__acoes {
    display: flex;
    align-items: center;
    gap: 6px;
}

.membro__acao--permissao {
    color: var(--cor-escura, #333);
}
```

Os estilos `.membro__acao`, `.modal-remover-participante` e seus elementos
filhos ja existentes podem ser reutilizados pelo modal de permissao.

## 8. Regras de banco e transacao

Use sempre `transaction.atomic()`:

```python
with transaction.atomic():
    membro.eh_admin = eh_admin_solicitado
    membro.save(update_fields=['eh_admin'])

    for calendario in turma.calendarios.all():
        membro_calendario, criado = MembroDeCalendario.objects.get_or_create(
            usuario=membro.usuario,
            calendario=calendario,
            defaults={
                'eh_admin': eh_admin_solicitado,
                'numero_paleta': membro.numero_paleta,
            },
        )
        if not criado and membro_calendario.eh_admin != eh_admin_solicitado:
            membro_calendario.eh_admin = eh_admin_solicitado
            membro_calendario.save(update_fields=['eh_admin'])
```

Detalhes importantes:

- somente atualiza calendarios com `calendario.turma = turma`;
- nao altera calendarios pessoais do usuario;
- cria o vinculo com calendario quando ele ainda nao existir;
- reutiliza o `numero_paleta` da turma ao criar o vinculo novo;
- atualiza apenas `eh_admin` em vinculos ja existentes;
- realiza turma e calendarios na mesma transacao.

Nao execute dois updates separados fora de `transaction.atomic()`.

## 9. Contratos HTTP

| Situacao | Resposta |
| --- | --- |
| Usuario nao autenticado | Redirecionamento do `login_required`. |
| Turma inexistente | 404. |
| Participante nao vinculado a turma | 404. |
| Ator nao administrador | 403. |
| Ator tenta alterar a si mesmo | 403. |
| Rebaixamento sem administrador restante | 403. |
| Estado ja solicitado | 302 com mensagem informativa. |
| Alteracao valida | 302 para a pagina da turma com mensagem de sucesso. |
| Cancelamento no dialogo | Nenhuma requisicao POST; dados intactos. |

## 10. Testes adicionados

A classe `AlterarPermissaoParticipanteTests` em
`mysite/apps/turmas/tests.py` cobre:

- promocao na turma;
- promocao no vinculo de calendario;
- rebaixamento na turma;
- rebaixamento no vinculo de calendario;
- bloqueio para membro comum;
- bloqueio para alteracao propria;
- bloqueio do rebaixamento sem administrador;
- estado ja solicitado;
- participante inexistente na turma;
- botoes visiveis ao administrador;
- botoes ocultos do membro comum.

Para validar manualmente no Django shell ou nos testes, use:

```python
from django.urls import reverse

url = reverse(
    'alterar_permissao_participante',
    args=[turma.id, usuario_alvo.id],
)
```

Promocao:

```python
self.client.post(url, {'eh_admin': 'true'})
```

Rebaixamento:

```python
self.client.post(url, {'eh_admin': 'false'})
```

## 11. Comandos de instalacao e validacao

No diretorio do projeto Django:

```bash
cd /workspaces/cap/2026-CAP-main/mysite
```

Instale as dependencias, caso ainda nao estejam instaladas:

```bash
pip install -r ../requirements.txt
```

Execute as migracoes:

```bash
/home/codespace/.python/current/bin/python manage.py migrate
```

Execute a suite do modulo de turmas:

```bash
/home/codespace/.python/current/bin/python manage.py test apps.turmas.tests
```

No ambiente configurado desta implementacao, o resultado esperado foi:

```text
Ran 31 tests
OK
```

## 12. Checklist de implementacao

- [ ] adicionar `HttpResponseForbidden` no import;
- [ ] adicionar a view de alteracao;
- [ ] registrar a rota canonica;
- [ ] incluir `eh_admin` no contexto do painel;
- [ ] adicionar botoes Promover/Rebaixar;
- [ ] adicionar formulario escondido `eh_admin=true` ou `eh_admin=false`;
- [ ] adicionar `csrf_token`;
- [ ] manter o cancelamento sem POST;
- [ ] confirmar a autenticacao na view;
- [ ] confirmar que o ator e administrador;
- [ ] confirmar que o usuario alvo pertence a turma;
- [ ] impedir alteracao da propria permissao;
- [ ] impedir rebaixamento do unico administrador;
- [ ] executar todas as atualizacoes em `transaction.atomic`;
- [ ] sincronizar apenas calendarios associados a esta turma;
- [ ] adicionar testes focados;
- [ ] executar `manage.py test apps.turmas.tests`.
