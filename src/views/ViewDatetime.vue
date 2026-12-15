<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import { getLocalTimeZone, parseDate, today } from '@internationalized/date'
import {
	CalendarRoot,
	CalendarHeader,
	CalendarHeading,
	CalendarPrev,
	CalendarNext,
	CalendarGrid,
	CalendarGridHead,
	CalendarGridBody,
	CalendarGridRow,
	CalendarHeadCell,
	CalendarCell,
	CalendarCellTrigger,
	DialogRoot,
	DialogPortal,
	DialogOverlay,
	DialogContent,
	DialogTitle,
} from 'reka-ui'
import UiBtn from '@/components/ui/UiBtn.vue'
import UiPageTitle from '@/components/ui/UiPageTitle.vue'
import UiLoader from '@/components/ui/UiLoader.vue'
import BookingConfirm from '@/components/booking/BookingConfirm.vue'
import { createAppointment } from '@/api/appointments'
import { registerPatient } from '@/api/users'
import { submitPatientBooking } from '@/api/patientBooking'
import { fullNameOf } from '@/api/coworkers'
import {
	branchServices,
	dropBranches,
	isBookingHoliday,
	getBranch,
	loadedBranch,
	nearestSlots,
	scheduleDates,
	slotGrid,
	shortAddress,
} from '@/api/branches'
import { apiErrorMessage } from '@/api/http'
import { LEAD_MS, useBooking } from '@/composables/useBooking'
import { useAuth } from '@/composables/useAuth'

const router = useRouter()
const {
	branchId,
	serviceId,
	masterId,
	date,
	time,
	reset,
	appointmentPayload,
	isComplete,
	patient,
	otherPerson,
	patientReady,
	fillPatient,
} = useBooking()
const { clientNameParts } = useAuth()

// Записаться можно только начиная с сегодняшнего дня.
const minDate = today(getLocalTimeZone())

// Филиал нужен ради расписания. Обычно он уже загружен шагом выбора филиала, но
// «Повторить» из истории ведёт сразу сюда — тогда запрашиваем сами.
const branch = ref(loadedBranch(branchId.value))
const loading = ref(!branch.value)
const failed = ref(false)

onMounted(async () => {
	if (!loading.value) return
	try {
		branch.value = await getBranch(branchId.value)
	} catch (e) {
		console.warn('[datetime] branch/index failed', e)
		failed.value = true
	} finally {
		loading.value = false
	}
})

// Услуга нужна раньше дней и сетки времени: от неё зависят и длительность
// приёма, и час закрытия (маммография идёт до 18:00, остальное до 17:00) —
// см. serviceDayEnd и fitSlots в @/api/branches. Объявление должно стоять выше
// openDates: watch по нему с immediate читает услугу прямо в setup.
const chosenService = computed(() =>
	branchServices(branch.value).find((service) => service.id === serviceId.value),
)

// Дни, когда выбранный врач принимает в этом филиале. Расписание приходит в
// филиале и покрывает только ближайшую неделю — дни за её пределами закрыты:
// их видно, но выбрать нельзя.
// Правило отдаём календарю как `is-date-unavailable`, а не `is-date-disabled`:
// тогда нерабочие дни получают `data-unavailable`, а прошедшие (их отсекает
// `min-value`) — `data-disabled`, и в вёрстке их можно развести по виду:
// прошедшие зачёркнуты, нерабочие просто бледные, рабочие чёрные.
const openDates = computed(() => scheduleDates(branch.value, masterId.value, chosenService.value))
const isDateClosed = (dateValue) => !openDates.value.has(dateValue.toString())

// День, с которого открываем экран: первый, где ещё осталось свободное время.
// Не просто первый рабочий — сегодня приём мог уже закончиться, и человек попал
// бы на день, где все часы серые. Это тот же день, что показан в карточке врача.
function firstOpenDate() {
	const nearest = nearestSlots(branch.value, masterId.value, 1, chosenService.value)?.date
	const [first] = [...openDates.value].sort()
	const day = nearest ?? first
	return day ? parseDate(day) : null
}

// Дня может не быть вовсе (у врача нет расписания) — тогда null, и время не
// выбирается.
const selectedDate = ref(null)
// Месяц в шапке календаря: без него экран открылся бы на текущем месяце, даже
// когда ближайший рабочий день уже в следующем.
const placeholder = ref(minDate)

// Ранее выбранный день возвращаем, только если он всё ещё открыт по расписанию.
function pickDate() {
	const saved = date.value ? parseDate(date.value) : null
	const keep = saved && saved.compare(minDate) >= 0 && !isDateClosed(saved)
	selectedDate.value = keep ? saved : firstOpenDate()
	if (selectedDate.value) placeholder.value = selectedDate.value
}

watch(openDates, pickDate, { immediate: true })

const monthFormatter = new Intl.DateTimeFormat('ru', { month: 'long' })
const monthLabel = (dateValue) =>
	monthFormatter.format(new Date(dateValue.year, dateValue.month - 1, 1))

// Периоды делят рабочий день пополам — утро и вторая половина. Подписи должны
// совпадать с рабочим днём из @/api/branches (DAY_START и DAY_END), а границы
// from/to нарочно шире: за ними слотов всё равно нет, их отсекает timeList().
const periods = [
	{ label: '10:00 - 13:00', from: 0, to: 13 },
	{ label: '13:00 - 18:00', from: 13, to: 24 },
]
const selectedPeriod = ref(periods[0].label)

const selectedTime = ref(null)

const hourOf = (t) => Number(t.split(':')[0])
const minuteOf = (t) => Number(t.split(':')[1])

// Часы приёма приходят из расписания филиала — те же, что показаны в карточке
// врача. Сетка зависит от врача, дня и услуги: у одного день с 10 до 17, у
// другого только 15:30 и 16:30, а маммография идёт до 18:00. Занят ли конкретный час, всё равно проверит бэкенд при создании.
const hours = computed(() =>
	selectedDate.value
		? slotGrid(branch.value, masterId.value, selectedDate.value.toString(), chosenService.value)
		: [],
)

// В сетке только то, что можно выбрать: занятые и уже прошедшие слоты не
// показываем вовсе (просьба клиники 23.10.2026; до этого они были серыми).
const visibleTimes = computed(() => {
	const period = periods.find((p) => p.label === selectedPeriod.value)
	return hours.value.filter(
		(slot) =>
			hourOf(slot.time) >= period.from && hourOf(slot.time) < period.to && canPick(slot),
	)
})

// Прошедшие часы в сетку не попадают (см. canPick ниже). Запаса перед
// ближайшей записью нет — LEAD_MS равен нулю, см. useBooking.
// На другие дни ограничение не действует — там доступны все часы.

// «Сейчас» подтягиваем раз в минуту — экран может быть открыт долго, и граница
// доступного времени должна ехать вместе с часами.
const now = ref(new Date())
let nowTimer = null
onMounted(() => {
	nowTimer = setInterval(() => (now.value = new Date()), 60_000)
})
onUnmounted(() => clearInterval(nowTimer))

// Слот ("HH:mm" на выбранную дату) как Date — чтобы сравнить с «сейчас».
function slotAt(dateValue, slot) {
	return new Date(
		dateValue.year,
		dateValue.month - 1,
		dateValue.day,
		hourOf(slot),
		minuteOf(slot),
	)
}

function isTooSoon(time) {
	if (!selectedDate.value) return true
	return slotAt(selectedDate.value, time) - now.value < LEAD_MS
}

// Выбрать можно свободный слот, который ещё не прошёл — см. slotGrid в
// @/api/branches. Объявлена функцией, а не стрелкой: visibleTimes выше по коду
// ссылается на неё, и всплытие тут нужно.
function canPick(slot) {
	return slot.free && !isTooSoon(slot.time)
}

// Слоты, которые можно выбрать в текущей половине дня — из них берём автовыбор.
const availableTimes = computed(() => visibleTimes.value.map((slot) => slot.time))

// Есть ли что выбрать хотя бы в другой половине дня: от этого зависит, что
// написать под пустой сеткой.
const dayHasFree = computed(() => hours.value.some(canPick))

// Если в первой половине дня выбирать уже нечего (всё прошло), сразу открываем
// период, где есть свободный слот — иначе пользователь упирается в сетку,
// где всё заблокировано.
function showPeriodWithFreeSlot() {
	const inPeriod = (period) =>
		hours.value.some(
			(slot) =>
				hourOf(slot.time) >= period.from && hourOf(slot.time) < period.to && canPick(slot),
		)
	if (inPeriod(periods.find((p) => p.label === selectedPeriod.value))) return
	selectedPeriod.value = (periods.find(inPeriod) ?? periods[0]).label
}

// Следим за часами, а не за датой: они меняются и когда доехало расписание.
watch(hours, showPeriodWithFreeSlot, { immediate: true })

// Первый доступный слот в периоде — чтобы кнопка не была вечно заблокирована.
watch(availableTimes, (list) => {
	if (!list.includes(selectedTime.value)) selectedTime.value = list[0] ?? null
})

// Сводка перед созданием записи: услуга, врач, дата со временем и филиал —
// всё берём из уже загруженного филиала, дополнительных запросов не нужно.
const confirming = ref(false)

const chosenDoctor = computed(() =>
	(branch.value?.coworkers ?? []).find((coworker) => coworker.id === masterId.value),
)

// ФИО целиком, с отчеством — разбор полей в @/api/coworkers.
const doctorName = computed(
	() => fullNameOf(chosenDoctor.value?.profile) || (chosenDoctor.value?.username ?? ''),
)

const dateFormatter = new Intl.DateTimeFormat('ru', {
	day: '2-digit',
	month: '2-digit',
	year: 'numeric',
})

// Строки сводки. step — роут шага, куда ведёт иконка; у даты и времени его нет,
// этот шаг открыт прямо под окном. fixed — строка без иконки вовсе: филиал у
// клиники один, шага выбора под ним нет, и менять там нечего.
const summary = computed(() => [
	{ label: 'Услуга', value: chosenService.value?.title ?? '', step: '/service' },
	{ label: 'Врач', value: doctorName.value, step: '/doctors' },
	{
		label: 'Дата / время',
		value: selectedDate.value
			? `${dateFormatter.format(selectedDate.value.toDate(getLocalTimeZone()))} / ${selectedTime.value}`
			: '',
		step: null,
	},
	{ label: 'Филиал', value: branch.value ? shortAddress(branch.value) : '', fixed: true },
])

// Кнопка экрана больше не создаёт запись сразу: сначала показываем сводку, где
// можно вернуться к любому шагу. Выбор фиксируем здесь же — сводка читает его
// из общего состояния записи.
function review() {
	if (!selectedDate.value || !selectedTime.value || isDateClosed(selectedDate.value)) return
	closedNotice.value = ''
	date.value = selectedDate.value.toString()
	time.value = selectedTime.value
	// ФИО подставляем из карточки клиента, если человек его ещё не вводил.
	fillPatient(clientNameParts.value)
	saveError.value = ''
	confirming.value = true
}

// «Изменить» у строки: закрываем окно и уходим на нужный шаг. У даты и времени
// шага нет — окно просто закрывается, экран под ним и есть этот шаг.
function edit(step) {
	confirming.value = false
	if (step) router.push(step)
}

// «Отменить запись» — просто закрыть окно и вернуться к выбору времени.
// Выбор не сбрасываем: человек мог передумать только насчёт отправки.
function cancel() {
	confirming.value = false
}

const saving = ref(false)
const saveError = ref('')
const patientDraft = {}
const closedMessage = 'В этот день клиника не работает. Выберите другую дату.'
const closedNotice = ref('')

async function refreshClosedDay() {
	confirming.value = false
	closedNotice.value = closedMessage
	date.value = null
	time.value = null
	selectedTime.value = null
	selectedDate.value = null
	dropBranches()
	loading.value = true
	try {
		branch.value = await getBranch(branchId.value)
		if (!branch.value) failed.value = true
	} catch {
		failed.value = true
	} finally {
		loading.value = false
	}
}

// Успех подтверждаем окном поверх экрана: мгновенный переход не читался —
// человек не понимал, оформилась запись или нет. Уйти с экрана можно только
// кнопкой в окне: закрыть его нечем (ни Esc, ни клик мимо), а фон под ним
// заблокирован — иначе человек оставался на шаге записи с уже созданной
// записью и мог оформить вторую.
const success = ref(false)

// Финал флоу: фиксируем выбор и создаём запись. При успехе состояние сбрасываем,
// чтобы следующая запись начиналась с чистого листа.
async function submit() {
	if (saving.value) return
	if (!patientReady()) {
		saveError.value = 'Укажите фамилию и имя русскими буквами.'
		return
	}
	if (!isComplete()) {
		saveError.value = 'Не хватает данных для записи — пройдите шаги заново.'
		return
	}

	saving.value = true
	saveError.value = ''
	try {
		if (isBookingHoliday(date.value)) return await refreshClosedDay()
		await submitPatientBooking({
			otherPerson: otherPerson.value,
			patient: patient.value,
			payload: appointmentPayload(),
			draft: patientDraft,
			register: registerPatient,
			create: createAppointment,
			newKey: () => crypto.randomUUID(),
		})
		reset()
		confirming.value = false
		success.value = true
	} catch (e) {
		if (apiErrorMessage(e, e.message) === closedMessage) {
			await refreshClosedDay()
			return
		}
		console.warn('[datetime] appointment/create failed', e)
		// Текст своих ошибок (проверки в patientBooking) показываем как есть, а у
		// ошибок axios message английский («Network Error») — там общий текст.
		const fallback = 'Не удалось создать запись. Попробуйте позже.'
		saveError.value = apiErrorMessage(e, e.isAxiosError ? fallback : e.message || fallback)
	} finally {
		saving.value = false
	}
}
</script>

<template>
	<div class="min-h-screen flex flex-col p-2.5">
		<UiPageTitle>Выбрать дату и время</UiPageTitle>

		<p v-if="closedNotice" role="alert" class="mb-2.5 rounded-card bg-card p-4 text-15 text-brand">
			{{ closedNotice }}
		</p>
		<UiLoader v-if="loading" label="Загружаем расписание" />

		<div v-else-if="failed" class="p-5 rounded-control bg-card text-13 text-gray">
			Не удалось загрузить расписание. Попробуйте позже.
		</div>

		<div v-else class="space-y-2.5 pb-2.5">
			<div class="p-4 rounded-card border border-hairline bg-page">
				<CalendarRoot
					v-slot="{ weekDays, grid }"
					v-model="selectedDate"
					v-model:placeholder="placeholder"
					:min-value="minDate"
					:is-date-unavailable="isDateClosed"
					:week-starts-on="1"
					weekday-format="short"
					locale="ru"
					class="select-none"
				>
					<CalendarHeader class="grid grid-cols-3 justify-between mb-2 px-1">
						<CalendarPrev
							class="text-lg text-left text-gray/50 capitalize hover:text-gray duration-60"
						>
							{{ monthLabel(grid[0].value.subtract({ months: 1 })) }}
						</CalendarPrev>
						<CalendarHeading
							class="text-lg text-center font-semibold text-black capitalize"
						>
							{{ monthLabel(grid[0].value) }}
						</CalendarHeading>
						<CalendarNext
							class="text-lg text-right text-gray/50 capitalize hover:text-gray duration-60"
						>
							{{ monthLabel(grid[0].value.add({ months: 1 })) }}
						</CalendarNext>
					</CalendarHeader>

					<CalendarGrid
						v-for="month in grid"
						:key="month.value.toString()"
						class="w-full border-collapse"
					>
						<CalendarGridHead>
							<CalendarGridRow
								class="grid grid-cols-7 pt-3 mb-1 border-t border-gray/10"
							>
								<CalendarHeadCell
									v-for="day in weekDays"
									:key="day"
									class="text-15 font-normal text-black capitalize"
								>
									{{ day }}
								</CalendarHeadCell>
							</CalendarGridRow>
						</CalendarGridHead>
						<CalendarGridBody class="grid gap-y-1">
							<CalendarGridRow
								v-for="(weekDates, index) in month.rows"
								:key="`week-${index}`"
								class="grid grid-cols-7 place-items-center"
							>
								<CalendarCell
									v-for="weekDate in weekDates"
									:key="weekDate.toString()"
									:date="weekDate"
								>
									<CalendarCellTrigger
										:day="weekDate"
										:month="month.value"
										class="flex items-center justify-center w-9 h-9 rounded-full text-15 text-black duration-60 data-outside-view:invisible data-outside-view:pointer-events-none data-disabled:line-through data-disabled:decoration-2 data-disabled:text-gray/40 data-disabled:pointer-events-none data-unavailable:text-gray/40 data-unavailable:pointer-events-none data-today:font-semibold data-selected:bg-day-selected data-selected:text-gray"
									/>
								</CalendarCell>
							</CalendarGridRow>
						</CalendarGridBody>
					</CalendarGrid>
				</CalendarRoot>
			</div>

			<div v-if="!openDates.size" class="p-5 rounded-control bg-card text-13 text-gray">
				На ближайшие дни у выбранного врача нет расписания — вернитесь назад и выберите
				другого.
			</div>

			<div v-else class="p-4 rounded-card bg-card space-y-2.5">
				<div class="grid grid-cols-2 gap-2.5">
					<button
						v-for="period in periods"
						:key="period.label"
						type="button"
						:class="
							selectedPeriod === period.label
								? 'bg-brand text-white'
								: 'border border-brand text-brand'
						"
						class="flex items-center justify-center min-h-9.25 py-1 px-2 rounded-control text-13 duration-40 active:scale-[0.984]"
						@click="selectedPeriod = period.label"
					>
						{{ period.label }}
					</button>
				</div>

				<div v-if="!availableTimes.length" class="py-2 text-13 text-center text-gray">
					{{
						dayHasFree
							? 'В это время свободных слотов нет — выберите другую половину дня.'
							: 'На этот день свободного времени больше нет — выберите другой.'
					}}
				</div>

				<!-- Только доступные слоты: занятые и прошедшие не показываем. -->
				<div class="grid grid-cols-4 gap-2.5">
					<button
						v-for="slot in visibleTimes"
						:key="slot.time"
						type="button"
						:class="
							selectedTime === slot.time
								? 'bg-brand text-white'
								: 'border border-brand text-brand'
						"
						class="flex items-center justify-center min-h-8.5 py-1 px-2 rounded-control text-13 duration-40 active:scale-[0.984]"
						@click="selectedTime = slot.time"
					>
						{{ slot.time }}
					</button>
				</div>
			</div>
		</div>

		<UiBtn
			:disabled="!selectedTime"
			class="sticky bottom-7 left-0 min-h-17.75 mt-auto mb-4.5 text-16 leading-[0.9] tracking-[-0.8px]"
			fluid
			@click="review"
		>
			Записаться
		</UiBtn>

		<BookingConfirm
			v-model:open="confirming"
			v-model:other-person="otherPerson"
			v-model:phone="patient.phone"
			v-model:last-name="patient.lastName"
			v-model:first-name="patient.firstName"
			v-model:middle-name="patient.middleName"
			:rows="summary"
			:saving="saving"
			:error="saveError"
			@confirm="submit"
			@cancel="cancel"
			@edit="edit"
		/>

		<DialogRoot :open="success">
			<DialogPortal>
				<DialogOverlay
					class="fixed inset-0 z-40 bg-black/40 data-[state=open]:animate-[overlay-in_0.2s_ease]"
				/>
				<!-- Закрыть нельзя: ни крестика, ни Esc, ни клика мимо. Выход один —
				     кнопка на главную. -->
				<DialogContent
					aria-describedby="undefined"
					class="fixed inset-0 z-50 m-auto h-fit w-[calc(100%-2.5rem)] max-w-85 py-10 px-6 rounded-control border border-brand text-center bg-card data-[state=open]:animate-[dialog-in_0.2s_ease]"
					@open-auto-focus.prevent
					@escape-key-down.prevent
					@pointer-down-outside.prevent
					@focus-outside.prevent
					@interact-outside.prevent
				>
					<DialogTitle class="text-lg font-normal text-gray">
						Ваша запись успешно оформлена!
					</DialogTitle>
					<UiBtn class="mt-6" to="/profile">Перейти в профиль</UiBtn>
				</DialogContent>
			</DialogPortal>
		</DialogRoot>
	</div>
</template>
