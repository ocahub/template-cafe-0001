<script setup lang="ts">
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const company = useRhCompany()
const v = computed(() => company.values.value)
const wa = computed(() => company.whatsappUrl())
// O contato fica no painel da loja; o WhatsApp dela e opcional depois do envio.
const { editing } = useRhSite()
const lead = useRhLead()
const { status, continueUrl } = lead
const form = reactive({ nome: '', whatsapp: '', email: '', mensagem: '', website: '' })
function send() {
  if (editing.value) return
  const text = `Olá! Sou ${form.nome}${form.whatsapp ? ` (${form.whatsapp})` : ''}, ${form.email}.\n\n${form.mensagem}`
  void lead.send({ name: form.nome, phone: form.whatsapp, email: form.email, message: form.mensagem, website: form.website }, { text, source: 'contato' })
}
</script>

<template>
  <section id="contato" class="section">
    <div class="wrap contact">
      <div>
        <RhText tag="h2" class="h2" path="title" :value="p.title" ph="Título" />
        <RhText tag="p" class="lede" style="margin-top:16px" path="lede" :value="p.lede" ph="Texto" ml />
        <p v-if="v.email" style="margin-top:28px"><a class="link" :href="`mailto:${v.email}`">{{ v.email }}</a></p>
        <p v-if="wa"><a class="link" :href="wa" target="_blank" rel="noopener">WhatsApp {{ v.whatsapp }}</a></p>
      </div>
      <form class="form" @submit.prevent="send">
        <div class="two">
          <label>Nome<input v-model="form.nome" name="nome" autocomplete="name" required></label>
          <label>WhatsApp<input v-model="form.whatsapp" name="whatsapp" type="tel" autocomplete="tel"></label>
        </div>
        <label>E-mail<input v-model="form.email" name="email" type="email" autocomplete="email" required></label>
        <label>Mensagem<textarea v-model="form.mensagem" name="mensagem" required /></label>
        <input v-model="form.website" name="website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" style="position:absolute;left:-9999px;width:1px;height:1px;opacity:0">
        <div><button class="btn btn-primary" type="submit"><RhText path="button" :value="p.button" ph="Botão" /></button></div>
        <p v-if="status" role="status">{{ status }} <a v-if="continueUrl" :href="continueUrl" target="_blank" rel="noopener" data-rh-lead="off" class="link">Continuar no WhatsApp</a></p>
      </form>
    </div>
  </section>
</template>
