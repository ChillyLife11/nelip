<script setup>
// Сводка перед созданием записи. Последний шаг флоу показывает всё, что выбрано,
// и даёт вернуться к любому шагу — иконкой рядом со строкой. Первой строкой —
// ФИО пациента, его можно поправить прямо здесь. Саму запись создаёт уже
// родитель по событию confirm.
import { computed, nextTick, ref, watch } from 'vue'
import { DialogRoot, DialogPortal, DialogOverlay, DialogContent, DialogTitle } from 'reka-ui'
import { Settings2, X } from '@lucide/vue'
import UiBtn from '@/components/ui/UiBtn.vue'
import { cyrillicName, validPatientPhone } from '@/api/patientBooking'
import { maskPhoneInput } from '@/composables/phoneMask'

const open = defineModel('open', { type: Boolean, default: false })

// ФИО пациента — обязательное поле записи (фамилия и имя; отчество есть не у
// всех). Подставляется из карточки клиента, человек может поправить.
const lastName = defineModel('lastName', { type: String, default: '' })
const firstName = defineModel('firstName', { type: String, default: '' })
const middleName = defineModel('middleName', { type: String, default: '' })
const otherPerson = defineModel('otherPerson', { type: Boolean, default: false })
const phone = defineModel('phone', { type: String, default: '' })

// Ошибка части ФИО: пустое обязательное поле или не русские буквы (имя из MAX
// бывает латиницей). Пустое отчество — не ошибка, оно есть не у всех.
const ONLY_RUSSIAN = 'Только русские буквы'
function nameError(value, emptyText) {
	if (!value.trim()) return emptyText
	return cyrillicName(value) ? '' : ONLY_RUSSIAN
}
const fieldErrors = computed(() => ({
	lastName: nameError(lastName.value, 'Укажите фамилию'),
	firstName: nameError(firstName.value, 'Укажите имя'),
	middleName: nameError(middleName.value, ''),
	phone:
		otherPerson.value && !validPatientPhone(phone.value)
			? 'Укажите корректный телефон пациента'
			: '',
}))
const nameReady = computed(() => !Object.values(fieldErrors.value).some(Boolean))

// Кнопка подтверждения всегда активна (просьба клиники 28.10.2026): по нажатию
// проверяем обязательные поля, подсвечиваем ошибочные красным с подписью
// под полем и прокручиваем окно к первому из них. До первого нажатия ошибок не
// показываем — пустое поле при открытии окна ещё не ошибка.
const showErrors = ref(false)
const errors = computed(() =>
	Object.fromEntries(
		Object.entries(fieldErrors.value).map(([field, text]) => [
			field,
			showErrors.value ? text : '',
		]),
	),
)

// Поля в порядке на экране — к первому ошибочному и прокручиваем.
const inputs = {
	lastName: ref(null),
	firstName: ref(null),
	middleName: ref(null),
	phone: ref(null),
}
const lastNameInput = inputs.lastName
const firstNameInput = inputs.firstName
const middleNameInput = inputs.middleName
const phoneInput = inputs.phone

async function confirm() {
	if (nameReady.value) {
		emit('confirm')
		return
	}
	showErrors.value = true
	editingName.value = true
	await nextTick()
	const first = Object.keys(inputs).find((field) => fieldErrors.value[field])
	inputs[first]?.value?.scrollIntoView({ behavior: 'smooth', block: 'center' })
}
const fullName = computed(() =>
	[lastName.value, firstName.value, middleName.value]
		.map((part) => part.trim())
		.filter(Boolean)
		.join(' '),
)

// Поля ввода показываем сразу, если ФИО неполное или не русскими буквами
// (латиница из MAX), — иначе по иконке, как у
// остальных строк сводки. Решаем в момент открытия окна, чтобы поля не
// схлопывались прямо под пальцами, когда человек дописал имя.
const editingName = ref(false)
watch(otherPerson, () => {
	editingName.value = true
	showErrors.value = false
})
watch(
	open,
	(isOpen) => {
		if (!isOpen) return
		editingName.value = !nameReady.value
		showErrors.value = false
	},
	{ immediate: true },
)

defineProps({
	// [{ label, value, step, fixed }] — step это роут шага, куда ведёт иконка.
	// Для шага, на котором мы уже стоим (дата и время), step не нужен.
	// fixed — строка, которую не поменять: иконки у неё нет.
	rows: {
		type: Array,
		default: () => [],
	},
	saving: Boolean,
	error: {
		type: String,
		default: '',
	},
})

const emit = defineEmits(['confirm', 'cancel', 'edit'])
</script>

<template>
	<DialogRoot v-model:open="open">
		<DialogPortal>
			<DialogOverlay
				class="fixed inset-0 z-40 bg-black/40 data-[state=open]:animate-[overlay-in_0.2s_ease] data-[state=closed]:animate-[overlay-out_0.2s_ease]"
			/>
			<DialogContent
				aria-describedby="undefined"
				@open-auto-focus.prevent
				class="fixed inset-0 z-50 m-auto h-fit max-h-[92vh] w-[92vw] max-w-100 overflow-y-auto p-6 rounded-4xl bg-card data-[state=open]:animate-[dialog-in_0.2s_ease] data-[state=closed]:animate-[dialog-out_0.15s_ease]"
			>
				<div class="flex items-start gap-2.5">
					<DialogTitle class="grow text-15 text-gray/60">Данные вашей записи</DialogTitle>
					<button
						type="button"
						class="shrink-0 text-gray/60 duration-60 active:scale-[0.92]"
						aria-label="Закрыть"
						@click="open = false"
					>
						<X :size="26" :stroke-width="1" />
					</button>
				</div>

				<fieldset :disabled="saving" class="min-w-0 disabled:opacity-70">
					<label class="mt-4 flex items-center gap-2.5 text-15 text-gray cursor-pointer">
						<input v-model="otherPerson" type="checkbox" class="peer sr-only" />
						<span
							aria-hidden="true"
							class="flex shrink-0 items-center justify-center w-5 h-5 rounded-control bg-secondary-soft peer-checked:bg-brand peer-checked:text-white peer-focus-visible:ring-2 peer-focus-visible:ring-brand"
						>
							<span v-if="otherPerson">✓</span>
						</span>
						<span>Записать другого человека</span>
					</label>
					<p v-if="otherPerson" class="mt-2 text-13 text-gray">
						Укажите данные пациента, который придёт на приём.
					</p>
					<dl class="mt-4 space-y-4">
						<div>
							<dt class="text-15 font-semibold text-black">ФИО:</dt>
							<dd
								v-if="!editingName"
								class="flex items-center gap-2 text-15 text-gray"
							>
								<span>{{ fullName }}</span>
								<button
									type="button"
									class="shrink-0 text-gray duration-60 active:scale-[0.92]"
									aria-label="Изменить: ФИО"
									@click="editingName = true"
								>
									<Settings2 :size="18" :stroke-width="1.5" />
								</button>
							</dd>
							<dd v-else class="mt-2 space-y-2">
								<div>
									<input
										ref="lastNameInput"
										v-model="lastName"
										type="text"
										autocomplete="family-name"
										placeholder="Фамилия *"
										:aria-invalid="Boolean(errors.lastName)"
										:class="
											errors.lastName
												? 'border-danger'
												: 'border-secondary-soft focus:border-brand'
										"
										class="block w-full py-2.5 px-4 rounded-control border bg-card-darker text-15 text-gray outline-none placeholder:text-gray/50"
									/>
									<p v-if="errors.lastName" class="mt-1 px-1 text-12 text-danger">
										{{ errors.lastName }}
									</p>
								</div>
								<div>
									<input
										ref="firstNameInput"
										v-model="firstName"
										type="text"
										autocomplete="given-name"
										placeholder="Имя *"
										:aria-invalid="Boolean(errors.firstName)"
										:class="
											errors.firstName
												? 'border-danger'
												: 'border-secondary-soft focus:border-brand'
										"
										class="block w-full py-2.5 px-4 rounded-control border bg-card-darker text-15 text-gray outline-none placeholder:text-gray/50"
									/>
									<p
										v-if="errors.firstName"
										class="mt-1 px-1 text-12 text-danger"
									>
										{{ errors.firstName }}
									</p>
								</div>
								<div>
									<input
										ref="middleNameInput"
										v-model="middleName"
										type="text"
										autocomplete="additional-name"
										placeholder="Отчество"
										:aria-invalid="Boolean(errors.middleName)"
										:class="
											errors.middleName
												? 'border-danger'
												: 'border-secondary-soft focus:border-brand'
										"
										class="block w-full py-2.5 px-4 rounded-control border bg-card-darker text-15 text-gray outline-none placeholder:text-gray/50"
									/>
									<p
										v-if="errors.middleName"
										class="mt-1 px-1 text-12 text-danger"
									>
										{{ errors.middleName }}
									</p>
								</div>
							</dd>
						</div>
						<div v-if="otherPerson">
							<dt class="text-15 font-semibold text-black">
								<label for="other-patient-phone">Телефон пациента:</label>
							</dt>
							<dd class="mt-2">
								<input
									id="other-patient-phone"
									ref="phoneInput"
									:value="phone"
									type="tel"
									inputmode="tel"
									autocomplete="off"
									placeholder="+7 (___) ___-__-__"
									:aria-invalid="Boolean(errors.phone)"
									:aria-describedby="
										errors.phone ? 'patient-phone-error' : undefined
									"
									:class="
										errors.phone
											? 'border-danger'
											: 'border-secondary-soft focus:border-brand'
									"
									class="block w-full py-2.5 px-4 rounded-control border bg-card-darker text-15 text-gray outline-none placeholder:text-gray/50"
									@input="phone = maskPhoneInput($event, phone)"
								/>
								<p
									v-if="errors.phone"
									id="patient-phone-error"
									class="mt-1 px-1 text-12 text-danger"
								>
									{{ errors.phone }}
								</p>
							</dd>
						</div>
						<div v-for="row in rows" :key="row.label">
							<dt class="text-15 font-semibold text-black">{{ row.label }}:</dt>
							<dd class="flex items-center gap-2 text-15 text-gray">
								<span>{{ row.value || '—' }}</span>
								<button
									v-if="!row.fixed"
									type="button"
									class="shrink-0 text-gray duration-60 active:scale-[0.92]"
									:aria-label="`Изменить: ${row.label}`"
									@click="emit('edit', row.step)"
								>
									<Settings2 :size="18" :stroke-width="1.5" />
								</button>
							</dd>
						</div>
					</dl>
				</fieldset>

				<p v-if="error" class="mt-4 text-13 text-center text-gray">{{ error }}</p>

				<div class="mt-8 space-y-2.5">
					<UiBtn fluid :disabled="saving" @click="confirm">
						{{ saving ? 'Записываем…' : 'Подтвердить запись' }}
					</UiBtn>
					<UiBtn color="secondary" soft fluid :disabled="saving" @click="emit('cancel')">
						Отменить запись
					</UiBtn>
				</div>
			</DialogContent>
		</DialogPortal>
	</DialogRoot>
</template>
