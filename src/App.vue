<template>
  <div class="finance-report">
    <div class="header">
      <div class="header-title">
        <h1>Финансовый отчет</h1>
        <div class="header-subtitle">
          <span v-if="selectedPeriod" class="badge badge-period">
            📅 {{ selectedPeriod }}
          </span>
          <span v-if="filters.organization" class="badge badge-org">
            {{ filters.organization }}
          </span>
          <span class="badge badge-type">
            {{ getReportTypeLabel(filters.reportType) }}
          </span>
        </div>
      </div>
    </div>

    <div class="section filters">
      <div class="filter-group">
        <div class="filter-item">
          <label>Период *</label>
          <div class="date-range">
            <input
              type="month"
              v-model="filters.startDate"
              :max="filters.endDate"
              class="input"
              @change="handleFilterChange"
            />
            <span class="date-separator">–</span>
            <input
              type="month"
              v-model="filters.endDate"
              :min="filters.startDate"
              class="input"
              @change="handleFilterChange"
            />
          </div>
        </div>

        <div class="filter-item">
          <label>Организация *</label>
          <select
            v-model="filters.organization"
            class="select"
            @change="handleFilterChange"
          >
            <option value="">Выберите организацию</option>
            <option value="СудЭксперт">СудЭксперт</option>
            <option value="Стройтехнология">Стройтехнология</option>
          </select>
        </div>

        <div class="filter-item">
          <label>Тип отчета</label>
          <div class="btn-group">
            <button
              @click="changeReportType('Оба')"
              :class="[
                'btn',
                filters.reportType === 'Оба' ? 'btn-primary' : 'btn-secondary',
              ]"
            >
              Оба
            </button>
            <button
              @click="changeReportType('Приход')"
              :class="[
                'btn',
                filters.reportType === 'Приход'
                  ? 'btn-primary'
                  : 'btn-secondary',
              ]"
            >
              Приход
            </button>
            <button
              @click="changeReportType('Расход')"
              :class="[
                'btn',
                filters.reportType === 'Расход'
                  ? 'btn-primary'
                  : 'btn-secondary',
              ]"
            >
              Расход
            </button>
          </div>
        </div>

        <div class="filter-actions">
          <button
            @click="handleLoadData"
            :disabled="!canLoad || loading"
            class="btn btn-success"
          >
            <span v-if="loading" class="spinner"></span>
            {{ loading ? "Загрузка..." : "Сформировать" }}
          </button>
          <button
            @click="handleExportToExcel"
            :disabled="!showReport"
            class="btn btn-export"
          >
            Экспорт в Excel
          </button>
          <button @click="handleResetFilters" class="btn btn-light">
            Сброс
          </button>
        </div>
      </div>
    </div>

    <div v-if="loading" class="loading">
      <div class="spinner-large"></div>
      <p>Загрузка данных...</p>
    </div>

    <div v-if="showReport" class="section">
      <div class="table-header">
        <div class="table-info">
          <span>🕒 Обновлено: {{ lastUpdated }}</span>
          <span>📋 Записей: {{ totalRecords }}</span>
        </div>
      </div>

      <div class="table-container">
        <table class="table">
          <thead>
            <tr>
              <th class="col-fixed">Статьи</th>
              <th v-for="month in months" :key="month.id">
                {{ month.shortName }}
              </th>
              <th class="col-total">Итого</th>
            </tr>
          </thead>
          <tbody>
            <template v-if="showRevenue">
              <tr
                v-for="item in revenueData"
                :key="'revenue-' + item.id"
                :class="['row-revenue', `level-${item.level}`]"
              >
                <td
                  class="col-fixed"
                  :style="{ paddingLeft: getItemPadding(item.level) }"
                >
                  <span v-if="item.level > 0" class="indent"></span>
                  {{ item.name }}
                  <span v-if="item.isTotal" class="total-badge">Итого</span>
                </td>
                <td v-for="month in months" :key="month.id">
                  {{ formatItemValue(item.values[month.key]) }}
                </td>
                <td class="col-total">
                  <strong>{{ formatItemValue(item.total) }}</strong>
                </td>
              </tr>
            </template>

            <template v-if="showCosts">
              <tr
                v-for="item in directCostsData"
                :key="'direct-' + item.id"
                :class="['row-cost', `level-${item.level}`]"
              >
                <td
                  class="col-fixed"
                  :style="{ paddingLeft: getItemPadding(item.level) }"
                >
                  <span v-if="item.level > 0" class="indent"></span>
                  {{ item.name }}
                  <span v-if="item.isTotal" class="total-badge">Итого</span>
                </td>
                <td v-for="month in months" :key="month.id">
                  {{ formatItemValue(item.values[month.key]) }}
                </td>
                <td class="col-total">
                  <strong>{{ formatItemValue(item.total) }}</strong>
                </td>
              </tr>

              <tr class="row-section">
                <td class="col-fixed">📊 Косвенные расходы</td>
                <td v-for="month in months" :key="month.id"></td>
                <td class="col-total"></td>
              </tr>

              <tr
                v-for="item in indirectCostsData"
                :key="'indirect-' + item.id"
                :class="['row-indirect', `level-${item.level}`]"
              >
                <td
                  class="col-fixed"
                  :style="{ paddingLeft: getItemPadding(item.level) }"
                >
                  <span v-if="item.level > 0" class="indent"></span>
                  {{ item.name }}
                  <span v-if="item.isTotal" class="total-badge">Итого</span>
                </td>
                <td v-for="month in months" :key="month.id">
                  {{ formatItemValue(item.values[month.key]) }}
                </td>
                <td class="col-total">
                  <strong>{{ formatItemValue(item.total) }}</strong>
                </td>
              </tr>

              <tr
                v-for="item in operatingCostsData"
                :key="'operating-' + item.id"
                :class="['row-operating', `level-${item.level}`]"
              >
                <td
                  class="col-fixed"
                  :style="{ paddingLeft: getItemPadding(item.level) }"
                >
                  <span v-if="item.level > 0" class="indent"></span>
                  {{ item.name }}
                  <span v-if="item.isTotal" class="total-badge">Итого</span>
                </td>
                <td v-for="month in months" :key="month.id">
                  {{ formatItemValue(item.values[month.key]) }}
                </td>
                <td class="col-total">
                  <strong>{{ formatItemValue(item.total) }}</strong>
                </td>
              </tr>
            </template>

            <tr class="row-indirect-total">
              <td class="col-fixed">
                <strong>Косвенные расходы</strong>
              </td>
              <td v-for="month in months" :key="month.id">
                <strong>{{
                  formatItemValue(indirectCostsTotal[month.key])
                }}</strong>
              </td>
              <td class="col-total">
                <strong>{{ formatItemValue(indirectCostsTotal.total) }}</strong>
              </td>
            </tr>

            <tr class="row-operating-total">
              <td class="col-fixed">
                <strong>ВСЕГО операционных расходов</strong>
              </td>
              <td v-for="month in months" :key="month.id">
                <strong>{{
                  formatItemValue(operatingCostsTotal[month.key])
                }}</strong>
              </td>
              <td class="col-total">
                <strong>{{
                  formatItemValue(operatingCostsTotal.total)
                }}</strong>
              </td>
            </tr>

            <tr class="row-profit">
              <td class="col-fixed">
                <strong>💰 {{ profitLabel }}</strong>
              </td>
              <td v-for="month in months" :key="month.id">
                <strong>{{ formatItemValue(profit[month.key]) }}</strong>
              </td>
              <td class="col-total">
                <strong>{{ formatItemValue(profit.total) }}</strong>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <div v-if="showEmptyState" class="empty">
      <div class="empty-icon">📊</div>
      <h3>Нет данных для отображения</h3>
      <p>Выберите период и организацию для формирования отчета</p>
    </div>

    <div v-if="showUpdateNotification" class="notification">
      <div class="notification-content">
        <span
          >⚠️ Фильтры были изменены. Нажмите "Сформировать" для обновления
          данных.</span
        >
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";

const filters = ref({
  startDate: "",
  endDate: "",
  organization: "",
  reportType: "Оба",
});

const loading = ref(false);
const showReport = ref(false);
const lastUpdated = ref("");
const apiData = ref(null);
const showUpdateNotification = ref(false);

const canLoad = computed(() => {
  return (
    filters.value.startDate &&
    filters.value.endDate &&
    filters.value.organization
  );
});

const selectedPeriod = computed(() => {
  if (!filters.value.startDate || !filters.value.endDate) return "";

  const start = new Date(filters.value.startDate + "-01");
  const end = new Date(filters.value.endDate + "-01");

  const formatDate = (date) => {
    const month = date.toLocaleString("ru", { month: "long" });
    return month.charAt(0).toUpperCase() + month.slice(1);
  };

  const startStr = `${formatDate(start)} ${start.getFullYear()}`;
  const endStr = `${formatDate(end)} ${end.getFullYear()}`;

  return startStr === endStr ? startStr : `${startStr} – ${endStr}`;
});

const months = computed(() => {
  if (!filters.value.startDate || !filters.value.endDate) return [];

  const start = new Date(filters.value.startDate + "-01");
  const end = new Date(filters.value.endDate + "-01");
  const result = [];

  let current = new Date(start);

  while (current <= end) {
    const month = current.toLocaleString("ru", { month: "short" });
    const year = current.getFullYear();
    const key = `m${current.getMonth() + 1}_${year}`;

    result.push({
      id: key,
      key,
      name: `${month} ${year}`,
      shortName: month.charAt(0).toUpperCase() + month.slice(1),
      year,
    });

    current.setMonth(current.getMonth() + 1);
  }

  return result;
});

const showRevenue = computed(() => {
  return (
    filters.value.reportType === "Оба" || filters.value.reportType === "Приход"
  );
});

const showCosts = computed(() => {
  return (
    filters.value.reportType === "Оба" || filters.value.reportType === "Расход"
  );
});

const profitLabel = computed(() => {
  if (filters.value.reportType === "Приход") return "Выручка";
  if (filters.value.reportType === "Расход") return "Убыток";
  return "Прибыль";
});

const revenueData = computed(() => {
  return apiData.value?.revenue || [];
});

const directCostsData = computed(() => {
  return apiData.value?.directCosts || [];
});

const indirectCostsData = computed(() => {
  return apiData.value?.indirectCosts || [];
});

const operatingCostsData = computed(() => {
  return apiData.value?.operatingCosts || [];
});

const indirectCostsTotal = computed(() => {
  const total = { total: 0 };

  months.value.forEach((month) => {
    total[month.key] = 0;
    if (indirectCostsData.value.length) {
      indirectCostsData.value.forEach((item) => {
        total[month.key] += item.values[month.key] || 0;
      });
    }
    total.total += total[month.key];
  });

  return total;
});

const operatingCostsTotal = computed(() => {
  const total = { total: 0 };

  months.value.forEach((month) => {
    total[month.key] = 0;
    if (operatingCostsData.value.length) {
      operatingCostsData.value.forEach((item) => {
        total[month.key] += item.values[month.key] || 0;
      });
    }
    total.total += total[month.key];
  });

  return total;
});

const totalRevenue = computed(() => {
  const total = { total: 0 };

  months.value.forEach((month) => {
    total[month.key] = 0;
    if (revenueData.value.length) {
      const totalItem = revenueData.value.find((item) => item.isTotal);
      if (totalItem) {
        total[month.key] = totalItem.values[month.key] || 0;
      }
    }
    total.total += total[month.key];
  });

  return total;
});

const totalDirectCosts = computed(() => {
  const total = { total: 0 };

  months.value.forEach((month) => {
    total[month.key] = 0;
    if (directCostsData.value.length) {
      const totalItem = directCostsData.value.find((item) => item.isTotal);
      if (totalItem) {
        total[month.key] = totalItem.values[month.key] || 0;
      }
    }
    total.total += total[month.key];
  });

  return total;
});

const profit = computed(() => {
  const result = { total: 0 };

  months.value.forEach((month) => {
    const revenue = totalRevenue.value[month.key] || 0;
    const directCosts = totalDirectCosts.value[month.key] || 0;
    const indirectCosts = indirectCostsTotal.value[month.key] || 0;
    const operatingCosts = operatingCostsTotal.value[month.key] || 0;

    if (filters.value.reportType === "Приход") {
      result[month.key] = revenue;
    } else if (filters.value.reportType === "Расход") {
      result[month.key] = -(directCosts + indirectCosts + operatingCosts);
    } else {
      result[month.key] =
        revenue - directCosts - indirectCosts - operatingCosts;
    }

    result.total += result[month.key];
  });

  return result;
});

const totalRecords = computed(() => {
  let count = 0;
  if (showRevenue.value) count += revenueData.value.length;
  if (showCosts.value)
    count +=
      directCostsData.value.length +
      indirectCostsData.value.length +
      operatingCostsData.value.length;
  return count;
});

const showEmptyState = computed(() => {
  return showReport.value && totalRecords.value === 0;
});

const formatItemValue = (value) => {
  if (value === null || value === undefined) return "0,00";
  return value.toLocaleString("ru-RU", {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  });
};

const getItemPadding = (level) => {
  return `${level * 20}px`;
};

const getReportTypeLabel = (type) => {
  const labels = {
    Приход: "📈 Приход",
    Расход: "📉 Расход",
    Оба: "📊 Приход и расход",
  };
  return labels[type] || type;
};

const handleFilterChange = () => {
  if (showReport.value) {
    showUpdateNotification.value = true;
  }
};

const changeReportType = (type) => {
  filters.value.reportType = type;
  handleFilterChange();
};

const generateMonthData = (baseValue) => {
  const data = {};
  months.value.forEach((month) => {
    data[month.key] = baseValue;
  });
  return data;
};

const calculateTotals = (items) => {
  items.forEach((item) => {
    let sum = 0;
    months.value.forEach((month) => {
      sum += item.values[month.key] || 0;
    });
    item.total = Math.round(sum * 100) / 100;
  });
  return items;
};

const handleLoadData = async () => {
  if (!canLoad.value) {
    alert("Заполните обязательные поля");
    return;
  }

  loading.value = true;
  showUpdateNotification.value = false;

  await new Promise((resolve) => setTimeout(resolve, 1200));

  apiData.value = {
    revenue: [],
    directCosts: [],
    indirectCosts: [],
    operatingCosts: [],
  };

  if (
    filters.value.reportType === "Приход" ||
    filters.value.reportType === "Оба"
  ) {
    const revenueChild1Value = 385911.72;
    const revenueChild2Value = 122550.68;

    const revenueChild1Data = generateMonthData(revenueChild1Value);
    const revenueChild2Data = generateMonthData(revenueChild2Value);

    const revenueTotalData = {};
    months.value.forEach((month) => {
      revenueTotalData[month.key] =
        (revenueChild1Data[month.key] || 0) +
        (revenueChild2Data[month.key] || 0);
    });

    apiData.value.revenue = [
      {
        id: 1,
        name: "Выручка от реализации услуг",
        level: 0,
        isTotal: true,
        values: revenueTotalData,
        total: 0,
      },
      {
        id: 2,
        name: "Подготовка заключения",
        level: 1,
        isTotal: false,
        values: revenueChild1Data,
        total: 0,
      },
      {
        id: 3,
        name: "Заверение электронной переписки",
        level: 1,
        isTotal: false,
        values: revenueChild2Data,
        total: 0,
      },
    ];
  }

  if (
    filters.value.reportType === "Расход" ||
    filters.value.reportType === "Оба"
  ) {
    const directCostsChild1Value = 80000.0;
    const directCostsChild2Value = 120000.0;

    const directCostsChild1Data = generateMonthData(directCostsChild1Value);
    const directCostsChild2Data = generateMonthData(directCostsChild2Value);

    const directCostsTotalData = {};
    months.value.forEach((month) => {
      directCostsTotalData[month.key] =
        (directCostsChild1Data[month.key] || 0) +
        (directCostsChild2Data[month.key] || 0);
    });

    apiData.value.directCosts = [
      {
        id: 4,
        name: "Себестоимость",
        level: 0,
        isTotal: true,
        values: directCostsTotalData,
        total: 0,
      },
      {
        id: 5,
        name: "Материалы и комплектующие",
        level: 1,
        isTotal: false,
        values: directCostsChild1Data,
        total: 0,
      },
      {
        id: 6,
        name: "Оплата труда экспертов",
        level: 1,
        isTotal: false,
        values: directCostsChild2Data,
        total: 0,
      },
    ];

    const indirectTaxiData = generateMonthData(15000);
    const indirectOrderedWorkData = generateMonthData(20000);
    const indirectStationeryData = generateMonthData(5000);
    const indirectBusinessTripsData = generateMonthData(10000);

    apiData.value.indirectCosts = [
      {
        id: 7,
        name: "Такси",
        level: 1,
        isTotal: false,
        values: indirectTaxiData,
        total: 0,
      },
      {
        id: 8,
        name: "Заказные работы",
        level: 1,
        isTotal: false,
        values: indirectOrderedWorkData,
        total: 0,
      },
      {
        id: 9,
        name: "Канцелярия",
        level: 1,
        isTotal: false,
        values: indirectStationeryData,
        total: 0,
      },
      {
        id: 10,
        name: "Командировочные",
        level: 1,
        isTotal: false,
        values: indirectBusinessTripsData,
        total: 0,
      },
    ];

    const operatingRentData = generateMonthData(50000);
    const operatingUtilitiesData = generateMonthData(15000);
    const operatingSalaryData = generateMonthData(120000);

    apiData.value.operatingCosts = [
      {
        id: 11,
        name: "Аренда офиса",
        level: 1,
        isTotal: false,
        values: operatingRentData,
        total: 0,
      },
      {
        id: 12,
        name: "Коммунальные услуги",
        level: 1,
        isTotal: false,
        values: operatingUtilitiesData,
        total: 0,
      },
      {
        id: 13,
        name: "Зарплата АУП",
        level: 1,
        isTotal: false,
        values: operatingSalaryData,
        total: 0,
      },
    ];
  }

  if (apiData.value.revenue.length) {
    apiData.value.revenue = calculateTotals(apiData.value.revenue);
  }
  if (apiData.value.directCosts.length) {
    apiData.value.directCosts = calculateTotals(apiData.value.directCosts);
  }
  if (apiData.value.indirectCosts.length) {
    apiData.value.indirectCosts = calculateTotals(apiData.value.indirectCosts);
  }
  if (apiData.value.operatingCosts.length) {
    apiData.value.operatingCosts = calculateTotals(
      apiData.value.operatingCosts
    );
  }

  lastUpdated.value = new Date().toLocaleString("ru-RU", {
    hour: "2-digit",
    minute: "2-digit",
    day: "2-digit",
    month: "2-digit",
    year: "numeric",
  });

  showReport.value = true;
  loading.value = false;
};

const handleResetFilters = () => {
  const today = new Date();
  const year = today.getFullYear();
  const month = String(today.getMonth() + 1).padStart(2, "0");

  filters.value = {
    startDate: `${year}-${month}`,
    endDate: `${year}-${month}`,
    organization: "СудЭксперт",
    reportType: "Оба",
  };

  apiData.value = null;
  showReport.value = false;
  showUpdateNotification.value = false;
};

const handleExportToExcel = () => {
  if (!showReport.value) return;

  const rows = [];

  const headers = ["Статьи", ...months.value.map((m) => m.name), "Итого"];
  rows.push(headers);

  if (showRevenue.value) {
    revenueData.value.forEach((item) => {
      const row = [
        (item.level > 0 ? "  " : "") + item.name,
        ...months.value.map((m) => item.values[m.key] || 0),
        item.total,
      ];
      rows.push(row);
    });
  }

  if (showCosts.value) {
    directCostsData.value.forEach((item) => {
      const row = [
        (item.level > 0 ? "  " : "") + item.name,
        ...months.value.map((m) => item.values[m.key] || 0),
        item.total,
      ];
      rows.push(row);
    });

    rows.push(["Косвенные расходы", ...months.value.map(() => ""), ""]);

    indirectCostsData.value.forEach((item) => {
      const row = [
        "  " + item.name,
        ...months.value.map((m) => item.values[m.key] || 0),
        item.total,
      ];
      rows.push(row);
    });

    operatingCostsData.value.forEach((item) => {
      const row = [
        "  " + item.name,
        ...months.value.map((m) => item.values[m.key] || 0),
        item.total,
      ];
      rows.push(row);
    });
  }

  rows.push([
    "Косвенные расходы",
    ...months.value.map((m) => indirectCostsTotal.value[m.key] || 0),
    indirectCostsTotal.value.total,
  ]);

  rows.push([
    "ВСЕГО операционных расходов",
    ...months.value.map((m) => operatingCostsTotal.value[m.key] || 0),
    operatingCostsTotal.value.total,
  ]);

  rows.push([
    profitLabel.value,
    ...months.value.map((m) => profit.value[m.key] || 0),
    profit.value.total,
  ]);

  let csvContent = "data:text/csv;charset=utf-8,\ufeff";

  rows.forEach((row) => {
    const escapedRow = row
      .map((cell) => {
        if (typeof cell === "number") {
          return cell.toFixed(2).replace(".", ",");
        }
        return `"${cell}"`;
      })
      .join(";");
    csvContent += escapedRow + "\r\n";
  });

  const encodedUri = encodeURI(csvContent);
  const link = document.createElement("a");
  link.setAttribute("href", encodedUri);
  link.setAttribute("download", `Финансовый отчет ${selectedPeriod.value}.csv`);
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
};

onMounted(() => {
  handleResetFilters();
});
</script>

<style scoped>
.finance-report {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
    Ubuntu, sans-serif;
  background: #f8f9fa;
  min-height: 100vh;
  padding: 16px;
  position: relative;
}

.header {
  background: white;
  padding: 20px 24px;
  margin-bottom: 16px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid #e6e7e9;
}

.header-title h1 {
  margin: 0 0 12px 0;
  color: #333;
  font-size: 24px;
  font-weight: 600;
}

.header-subtitle {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border-radius: 16px;
  font-size: 13px;
  font-weight: 500;
}

.badge-period {
  background: #e6f7ff;
  color: #0066cc;
  border: 1px solid #b3e0ff;
}

.badge-org {
  background: #f6f7f8;
  color: #525c69;
  border: 1px solid #dfe2e6;
}

.badge-type {
  background: #fff3cd;
  color: #856404;
  border: 1px solid #ffeaa7;
}

.section {
  background: white;
  padding: 20px 24px;
  margin-bottom: 16px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid #e6e7e9;
}

.filters {
  background: #f6f7f8;
}

.filter-group {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.filter-item {
  flex: 1;
  min-width: 200px;
}

.filter-item label {
  display: block;
  margin-bottom: 8px;
  font-size: 13px;
  color: #525c69;
  font-weight: 500;
}

.input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #dfe2e6;
  border-radius: 8px;
  font-size: 14px;
  background: white;
  transition: all 0.2s;
}

.input:focus {
  outline: none;
  border-color: #2fc6f6;
  box-shadow: 0 0 0 3px rgba(47, 198, 246, 0.1);
}

.date-range {
  display: flex;
  align-items: center;
  gap: 8px;
}

.date-separator {
  color: #a0a4ae;
  font-weight: 500;
}

.select {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #dfe2e6;
  border-radius: 8px;
  font-size: 14px;
  background: white;
  cursor: pointer;
  transition: all 0.2s;
}

.select:focus {
  outline: none;
  border-color: #2fc6f6;
  box-shadow: 0 0 0 3px rgba(47, 198, 246, 0.1);
}

.btn-group {
  display: flex;
  gap: 8px;
}

.btn {
  padding: 10px 16px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}

.btn:hover {
  transform: translateY(-1px);
}

.btn:active {
  transform: translateY(0);
}

.btn-primary {
  background: #2fc6f6;
  color: white;
}

.btn-primary:hover {
  background: #1db4e4;
}

.btn-secondary {
  background: #f6f7f8;
  color: #525c69;
  border: 1px solid #dfe2e6;
}

.btn-secondary:hover {
  background: #e6e7e9;
}

.btn-success {
  background: #9dcf00;
  color: white;
}

.btn-success:hover {
  background: #8dbf00;
}

.btn-export {
  background: #107c41;
  color: white;
}

.btn-export:hover:not(:disabled) {
  background: #0d6635;
}

.btn-light {
  background: white;
  color: #525c69;
  border: 1px solid #dfe2e6;
}

.btn-light:hover {
  background: #f6f7f8;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.spinner {
  width: 16px;
  height: 16px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.loading {
  text-align: center;
  padding: 60px 20px;
}

.spinner-large {
  width: 40px;
  height: 40px;
  border: 3px solid #f3f3f3;
  border-top-color: #2fc6f6;
  border-radius: 50%;
  margin: 0 auto 16px;
  animation: spin 1s linear infinite;
}

.table-header {
  padding: 16px 0;
  border-bottom: 1px solid #e6e7e9;
  margin-bottom: 16px;
}

.table-info {
  display: flex;
  gap: 20px;
  color: #828b95;
  font-size: 13px;
  flex-wrap: wrap;
}

.table-container {
  width: 100%;
  overflow-x: auto;
  border-radius: 8px;
  border: 1px solid #e6e7e9;
}

.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
}

.table th {
  background: #f6f7f8;
  padding: 14px 16px;
  text-align: right;
  font-weight: 600;
  color: #525c69;
  border-bottom: 1px solid #e6e7e9;
  white-space: nowrap;
  min-width: 100px;
}

.table th:first-child {
  text-align: left;
  position: sticky;
  left: 0;
  background: #f6f7f8;
  z-index: 10;
}

.table td {
  padding: 14px 16px;
  text-align: right;
  white-space: nowrap;
  border-bottom: 1px solid #f6f7f8;
}

.table td:first-child {
  text-align: left;
  position: sticky;
  left: 0;
  background: white;
  z-index: 9;
}

.col-fixed {
  min-width: 280px;
  max-width: 400px;
  position: sticky;
  left: 0;
  background: white;
  z-index: 9;
}

.col-total {
  background: #fafafa;
  font-weight: 600;
  min-width: 120px;
  position: sticky;
  right: 0;
  z-index: 8;
}

.indent {
  display: inline-block;
  width: 16px;
  height: 16px;
  margin-right: 4px;
}

.row-revenue td:not(:first-child) {
  color: #9dcf00;
}

.row-cost td:not(:first-child) {
  color: #ff5752;
}

.row-indirect td:not(:first-child) {
  color: #ff9800;
}

.row-operating td:not(:first-child) {
  color: #ff6b6b;
}

.level-0 {
  font-weight: 600;
  background: #fafafa;
}

.level-0 td:first-child {
  background: #fafafa;
}

.level-1 {
  color: #525c69;
}

.total-badge {
  background: #fff3cd;
  color: #856404;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 11px;
  margin-left: 8px;
  font-weight: 500;
}

.row-section {
  background: #fff9e6;
  border-top: 2px solid #ffe066;
}

.row-section td {
  padding: 16px;
  font-weight: 600;
  color: #e6b800;
}

.row-indirect-total {
  background: #fff3e0;
  border-top: 2px solid #ffcc80;
}

.row-indirect-total td {
  padding: 16px;
  color: #ef6c00;
  font-weight: 600;
}

.row-operating-total {
  background: #ffebee;
  border-top: 2px solid #ffcdd2;
}

.row-operating-total td {
  padding: 16px;
  color: #d32f2f;
  font-weight: 600;
}

.row-profit {
  background: #e8f5e9;
  border-top: 3px solid #4caf50;
}

.row-profit td {
  padding: 18px 16px;
  color: #2e7d32;
  font-size: 14px;
  font-weight: 700;
}

.empty {
  text-align: center;
  padding: 80px 20px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid #e6e7e9;
}

.empty-icon {
  font-size: 64px;
  margin-bottom: 20px;
  opacity: 0.3;
}

.empty h3 {
  margin: 0 0 8px 0;
  color: #333;
  font-size: 18px;
  font-weight: 600;
}

.empty p {
  color: #828b95;
  margin: 0;
  font-size: 14px;
}

.filter-actions {
  display: flex;
  gap: 8px;
  align-items: flex-end;
}

.notification {
  position: fixed;
  bottom: 20px;
  right: 20px;
  z-index: 1000;
  animation: slideIn 0.3s ease-out;
}

.notification-content {
  background: #fff3cd;
  border: 1px solid #ffeaa7;
  border-radius: 8px;
  padding: 12px 20px;
  color: #856404;
  font-weight: 500;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  gap: 8px;
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

@media (max-width: 768px) {
  .finance-report {
    padding: 12px;
  }

  .header,
  .section {
    padding: 16px;
  }

  .filter-item {
    min-width: 100%;
  }

  .filter-actions {
    width: 100%;
    flex-wrap: wrap;
  }

  .btn {
    flex: 1;
    min-width: 120px;
  }

  .col-fixed {
    min-width: 200px;
  }

  .notification {
    left: 16px;
    right: 16px;
    bottom: 16px;
  }
}
</style>
