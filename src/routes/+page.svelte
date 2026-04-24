<script lang="ts">
  import { onMount } from 'svelte';
  import Chart from 'chart.js/auto';

  type Transaction = {
    id: string;
    date: Date;
    description: string;
    amount: number;
    source: 'manual' | 'recurring';
    recurringBillId?: string;
  };

  type RecurringBill = {
    id: string;
    description: string;
    amount: number;
    dayOfMonth: number;
    startDate: Date;
  };

  type ForecastPoint = Transaction & {
    balance: number;
  };

  const today = new Date();
  const defaultDate = formatDateInput(today);
  const defaultBillStart = formatDateInput(today);

  let transactions = $state<Transaction[]>([]);
  let recurringBills = $state<RecurringBill[]>([]);

  let date = $state(defaultDate);
  let description = $state('');
  let amount = $state('');

  let billDescription = $state('');
  let billAmount = $state('');
  let billDayOfMonth = $state(String(today.getDate()));
  let billStartDate = $state(defaultBillStart);
  let forecastMonths = $state('6');

  let canvas: HTMLCanvasElement | null = null;
  let chart: Chart<'line', number[], string> | null = null;

  function createId(prefix: string) {
    return `${prefix}-${Math.random().toString(36).slice(2, 10)}`;
  }

  function formatDateInput(value: Date) {
    const year = value.getFullYear();
    const month = String(value.getMonth() + 1).padStart(2, '0');
    const day = String(value.getDate()).padStart(2, '0');
    return `${year}-${month}-${day}`;
  }

  function clampDayOfMonth(year: number, monthIndex: number, preferredDay: number) {
    const lastDay = new Date(year, monthIndex + 1, 0).getDate();
    return Math.min(preferredDay, lastDay);
  }

  function buildMonthlyOccurrences(
    bill: RecurringBill,
    monthsAhead: number,
    startAnchor: Date
  ): Transaction[] {
    const occurrences: Transaction[] = [];
    const anchorMonth = new Date(startAnchor.getFullYear(), startAnchor.getMonth(), 1);
    const firstAllowedDate = new Date(
      bill.startDate.getFullYear(),
      bill.startDate.getMonth(),
      bill.startDate.getDate()
    );

    for (let offset = 0; offset < monthsAhead; offset += 1) {
      const targetMonth = new Date(anchorMonth.getFullYear(), anchorMonth.getMonth() + offset, 1);
      const occurrenceDay = clampDayOfMonth(
        targetMonth.getFullYear(),
        targetMonth.getMonth(),
        bill.dayOfMonth
      );
      const occurrenceDate = new Date(
        targetMonth.getFullYear(),
        targetMonth.getMonth(),
        occurrenceDay
      );

      if (occurrenceDate < firstAllowedDate) continue;

      occurrences.push({
        id: createId('recurring-entry'),
        date: occurrenceDate,
        description: bill.description,
        amount: bill.amount,
        source: 'recurring',
        recurringBillId: bill.id
      });
    }

    return occurrences;
  }

  function addTransaction() {
    const parsedAmount = Number.parseFloat(amount);

    if (!date || Number.isNaN(parsedAmount)) return;

    transactions = [
      ...transactions,
      {
        id: createId('manual-entry'),
        date: new Date(`${date}T00:00:00`),
        description: description.trim(),
        amount: parsedAmount,
        source: 'manual'
      }
    ];

    date = defaultDate;
    description = '';
    amount = '';
  }

  function addRecurringBill() {
    const parsedAmount = Number.parseFloat(billAmount);
    const parsedDay = Number.parseInt(billDayOfMonth, 10);

    if (!billStartDate || Number.isNaN(parsedAmount) || Number.isNaN(parsedDay)) return;

    recurringBills = [
      ...recurringBills,
      {
        id: createId('bill'),
        description: billDescription.trim() || 'Recurring bill',
        amount: parsedAmount,
        dayOfMonth: Math.min(Math.max(parsedDay, 1), 31),
        startDate: new Date(`${billStartDate}T00:00:00`)
      }
    ];

    billDescription = '';
    billAmount = '';
    billDayOfMonth = String(today.getDate());
    billStartDate = defaultBillStart;
  }

  const horizonMonths = $derived.by<number>(() => {
    const parsed = Number.parseInt(forecastMonths, 10);
    return Math.min(Math.max(Number.isNaN(parsed) ? 6 : parsed, 1), 24);
  });

  const recurringTransactions = $derived.by<Transaction[]>(() =>
    recurringBills.flatMap((bill) => buildMonthlyOccurrences(bill, horizonMonths, today))
  );

  const allTransactions = $derived.by<Transaction[]>(() => [
    ...transactions,
    ...recurringTransactions
  ]);

  const sorted = $derived.by<Transaction[]>(() =>
    [...allTransactions].sort((a, b) => a.date.getTime() - b.date.getTime())
  );

  const forecast = $derived.by<ForecastPoint[]>(() => {
    let runningBalance = 0;

    return sorted.map((transaction) => {
      runningBalance += transaction.amount;

      return {
        ...transaction,
        balance: runningBalance
      };
    });
  });

  const totals = $derived.by(() => {
    const recurringOutflow = recurringTransactions.reduce((sum, item) => sum + item.amount, 0);
    const manualNet = transactions.reduce((sum, item) => sum + item.amount, 0);
    const endingBalance = forecast.at(-1)?.balance ?? 0;

    return {
      recurringOutflow,
      manualNet,
      endingBalance
    };
  });

  $effect(() => {
    if (!chart) return;

    chart.data.labels = forecast.map((point) =>
      `${point.date.toLocaleDateString()}${point.source === 'recurring' ? ' • bill' : ''}`
    );
    chart.data.datasets[0].data = forecast.map((point) => point.balance);
    chart.update();
  });

  onMount(() => {
    if (!canvas) return;

    chart = new Chart(canvas, {
      type: 'line',
      data: {
        labels: [],
        datasets: [
          {
            label: 'Projected Balance',
            data: [],
            borderColor: '#0f766e',
            backgroundColor: 'rgba(15, 118, 110, 0.18)',
            fill: true,
            tension: 0.28
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false
      }
    });

    return () => {
      chart?.destroy();
      chart = null;
    };
  });
</script>

<svelte:head>
  <title>Cash Flow Forecast</title>
</svelte:head>

<section class="hero">
  <div>
    <p class="eyebrow">Cash Flow Studio</p>
    <h1>Monthly bills now roll forward automatically.</h1>
    <p class="lede">
      Add one-off transactions, define recurring bills once, and preview how they shape your balance over the next few months.
    </p>
  </div>

  <div class="summary-grid">
    <article class="summary-card">
      <span>Forecast horizon</span>
      <strong>{horizonMonths} months</strong>
    </article>
    <article class="summary-card">
      <span>Recurring total</span>
      <strong>{totals.recurringOutflow.toLocaleString(undefined, { style: 'currency', currency: 'USD' })}</strong>
    </article>
    <article class="summary-card">
      <span>Projected ending balance</span>
      <strong>{totals.endingBalance.toLocaleString(undefined, { style: 'currency', currency: 'USD' })}</strong>
    </article>
  </div>
</section>

<section class="form-grid">
  <form class="panel form-panel" onsubmit={(event) => event.preventDefault()}>
    <div class="panel-heading">
      <h2>One-off transaction</h2>
      <p>Use this for paychecks, refunds, or any manual adjustment.</p>
    </div>

    <label>
      <span>Date</span>
      <input bind:value={date} type="date" />
    </label>

    <label>
      <span>Description</span>
      <input bind:value={description} placeholder="Paycheck, groceries, refund..." type="text" />
    </label>

    <label>
      <span>Amount</span>
      <input bind:value={amount} inputmode="decimal" placeholder="-125.50 or 2400" step="0.01" type="number" />
    </label>

    <button onclick={addTransaction} type="submit">Add transaction</button>
  </form>

  <form class="panel form-panel" onsubmit={(event) => event.preventDefault()}>
    <div class="panel-heading">
      <h2>Recurring monthly bill</h2>
      <p>Define the bill once and the forecast engine will generate each month’s occurrence.</p>
    </div>

    <label>
      <span>Bill name</span>
      <input bind:value={billDescription} placeholder="Rent, internet, utilities..." type="text" />
    </label>

    <label>
      <span>Monthly amount</span>
      <input bind:value={billAmount} inputmode="decimal" placeholder="-1450" step="0.01" type="number" />
    </label>

    <label>
      <span>Day of month</span>
      <input bind:value={billDayOfMonth} min="1" max="31" type="number" />
    </label>

    <label>
      <span>Start date</span>
      <input bind:value={billStartDate} type="date" />
    </label>

    <label>
      <span>Forecast months</span>
      <input bind:value={forecastMonths} min="1" max="24" type="number" />
    </label>

    <button onclick={addRecurringBill} type="submit">Add recurring bill</button>
  </form>
</section>

<section class="panel">
  <div class="panel-heading">
    <h2>Forecast curve</h2>
    <p>The chart combines manual entries with generated recurring bills.</p>
  </div>

  <div class="chart-shell">
    <canvas bind:this={canvas}></canvas>
  </div>
</section>

<section class="list-grid">
  <section class="panel">
    <div class="panel-heading">
      <h2>Recurring bill engine</h2>
      <p>{recurringBills.length} active bill{recurringBills.length === 1 ? '' : 's'} feeding the forecast.</p>
    </div>

    {#if recurringBills.length === 0}
      <p class="empty">Add a monthly bill to start generating projected charges.</p>
    {:else}
      <ul class="bill-list">
        {#each recurringBills as bill}
          <li>
            <div>
              <strong>{bill.description}</strong>
              <span>Starts {bill.startDate.toLocaleDateString()} • due on day {bill.dayOfMonth}</span>
            </div>
            <strong>{bill.amount.toLocaleString(undefined, { style: 'currency', currency: 'USD' })}</strong>
          </li>
        {/each}
      </ul>
    {/if}
  </section>

  <section class="panel">
    <div class="panel-heading">
      <h2>Combined forecast</h2>
      <p>Manual and recurring entries sorted together by date.</p>
    </div>

    {#if forecast.length === 0}
      <p class="empty">Add a transaction or recurring bill to see your running balance.</p>
    {:else}
      <ul class="forecast-list">
        {#each forecast as item}
          <li>
            <div>
              <strong>{item.description || 'Untitled transaction'}</strong>
              <span>
                {item.date.toLocaleDateString()} • {item.source === 'recurring' ? 'Recurring bill' : 'Manual entry'}
              </span>
            </div>
            <div class="amounts">
              <span>{item.amount.toLocaleString(undefined, { style: 'currency', currency: 'USD' })}</span>
              <strong>{item.balance.toLocaleString(undefined, { style: 'currency', currency: 'USD' })}</strong>
            </div>
          </li>
        {/each}
      </ul>
    {/if}
  </section>
</section>

<style>
  :global(body) {
    margin: 0;
    font-family: "Segoe UI", sans-serif;
    background:
      radial-gradient(circle at top left, rgba(45, 212, 191, 0.24), transparent 25%),
      radial-gradient(circle at bottom right, rgba(14, 116, 144, 0.12), transparent 30%),
      linear-gradient(180deg, #f4fffd 0%, #edf7f5 100%);
    color: #102a2a;
  }

  :global(*) {
    box-sizing: border-box;
  }

  .hero,
  .panel,
  .form-grid,
  .list-grid {
    width: min(1120px, calc(100% - 2rem));
    margin: 1.5rem auto;
  }

  .hero {
    padding-top: 1.5rem;
    display: grid;
    gap: 1.2rem;
  }

  .eyebrow {
    margin: 0 0 0.5rem;
    text-transform: uppercase;
    letter-spacing: 0.14em;
    font-size: 0.8rem;
    color: #0f766e;
  }

  h1 {
    margin: 0;
    font-size: clamp(2rem, 4vw, 3.6rem);
    line-height: 1;
  }

  .lede {
    max-width: 65ch;
    color: #456564;
    margin: 0.85rem 0 0;
    font-size: 1.05rem;
  }

  .summary-grid,
  .form-grid,
  .list-grid {
    display: grid;
    gap: 1rem;
  }

  .summary-grid {
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  }

  .summary-card,
  .panel {
    background: rgba(255, 255, 255, 0.82);
    border: 1px solid rgba(183, 217, 211, 0.85);
    border-radius: 1.25rem;
    box-shadow: 0 18px 60px rgba(16, 42, 42, 0.08);
  }

  .summary-card {
    padding: 1rem 1.1rem;
    display: grid;
    gap: 0.35rem;
  }

  .summary-card span,
  label span,
  .panel-heading p,
  .empty,
  .bill-list span,
  .forecast-list span {
    color: #456564;
  }

  .summary-card strong {
    font-size: 1.25rem;
  }

  .panel {
    padding: 1.25rem;
  }

  .panel-heading {
    margin-bottom: 1rem;
  }

  .panel-heading h2 {
    margin: 0 0 0.35rem;
  }

  .panel-heading p,
  .empty {
    margin: 0;
  }

  .form-grid {
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    align-items: start;
  }

  .form-panel {
    display: grid;
    gap: 0.9rem;
  }

  label {
    display: grid;
    gap: 0.4rem;
    font-size: 0.95rem;
  }

  input,
  button {
    border: 1px solid #b7d9d3;
    border-radius: 0.8rem;
    padding: 0.85rem 1rem;
    font: inherit;
  }

  input {
    background: rgba(255, 255, 255, 0.92);
  }

  button {
    background: linear-gradient(135deg, #0f766e, #155e75);
    color: #fff;
    cursor: pointer;
  }

  .chart-shell {
    height: 360px;
  }

  .bill-list,
  .forecast-list {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    gap: 0.85rem;
  }

  .bill-list li,
  .forecast-list li {
    display: flex;
    justify-content: space-between;
    gap: 1rem;
    padding-bottom: 0.85rem;
    border-bottom: 1px solid #e0efeb;
  }

  .bill-list li:last-child,
  .forecast-list li:last-child {
    border-bottom: 0;
    padding-bottom: 0;
  }

  .bill-list div,
  .forecast-list div {
    display: grid;
    gap: 0.2rem;
  }

  .amounts {
    text-align: right;
  }

  @media (max-width: 720px) {
    .bill-list li,
    .forecast-list li {
      flex-direction: column;
    }

    .amounts {
      text-align: left;
    }
  }
</style>
