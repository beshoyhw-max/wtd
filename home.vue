    <template>
        <div class="parentDashboard">
          <!-- Filter Bar -->
        <div class="filter-bar">
        <div class="filter-group">
          <label class="filter-label">L2部门</label>
          <select v-model="filters.l2" class="filter-select">
            <option value="">Select L2</option>
            <option v-for="dept in l2Options" :key="dept" :value="dept">{{ dept }}</option>
          </select>
        </div>
      
        <div class="filter-group">
          <label class="filter-label">L3部门</label>
          <select v-model="filters.l3" class="filter-select">
            <option value="">Select L3</option>
            <option v-for="subDept in l3Options" :key="subDept" :value="subDept">{{ subDept }}</option>
          </select>
        </div>
      
        <div class="filter-group">
          <label class="filter-label">出差天数</label>
          <svg viewBox="0 0 16 16" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width=".83vw" height=".83vw" fill="none">
            <rect id="Information 1" width=".83vw" height=".83vw" x="0.000000" y="0.000000" />
            <path id="Vector 13" d="M12.714 12.7142C13.9204 11.5078 14.6666 9.8411 14.6666 8.00016C14.6666 6.15923 13.9204 4.49256 12.714 3.28612C11.5076 2.07969 9.84091 1.3335 7.99998 1.3335C6.15905 1.3335 4.49238 2.07969 3.28593 3.28612C2.07951 4.49256 1.33331 6.15923 1.33331 8.00016C1.33331 9.8411 2.07951 11.5078 3.28593 12.7142C4.49238 13.9206 6.15905 14.6668 7.99998 14.6668C9.84091 14.6668 11.5076 13.9206 12.714 12.7142Z" fill-rule="nonzero" stroke="rgb(46,100,220)" stroke-linejoin="round" stroke-width="1.5" />
            <path id="Vector 14" d="M8.00002 3.6665C8.46025 3.6665 8.83335 4.0396 8.83335 4.49984C8.83335 4.96007 8.46025 5.33317 8.00002 5.33317C7.53979 5.33317 7.16669 4.96007 7.16669 4.49984C7.16669 4.0396 7.53979 3.6665 8.00002 3.6665Z" fill="rgb(46,100,220)" fill-rule="evenodd" />
            <path id="Vector 15" d="M8.16667 11.3332L8.16667 6.6665L7.83333 6.6665L7.5 6.6665" fill-rule="nonzero" stroke="rgb(46,100,220)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" />
            <path id="Vector 16" d="M7 11.3335L9.33333 11.3335" stroke="rgb(46,100,220)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" />
          </svg>
          <input type="number" class="filter-input" placeholder="" />
        </div>
      
        
      
        <div class="filter-group">
          <label class="filter-label">出差比例</label>
          <svg viewBox="0 0 16 16" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width=".83vw" height=".83vw" fill="none">
            <rect id="Information 1" width=".83vw" height=".83vw" x="0.000000" y="0.000000" />
            <path id="Vector 13" d="M12.714 12.7142C13.9204 11.5078 14.6666 9.8411 14.6666 8.00016C14.6666 6.15923 13.9204 4.49256 12.714 3.28612C11.5076 2.07969 9.84091 1.3335 7.99998 1.3335C6.15905 1.3335 4.49238 2.07969 3.28593 3.28612C2.07951 4.49256 1.33331 6.15923 1.33331 8.00016C1.33331 9.8411 2.07951 11.5078 3.28593 12.7142C4.49238 13.9206 6.15905 14.6668 7.99998 14.6668C9.84091 14.6668 11.5076 13.9206 12.714 12.7142Z" fill-rule="nonzero" stroke="rgb(46,100,220)" stroke-linejoin="round" stroke-width="1.5" />
            <path id="Vector 14" d="M8.00002 3.6665C8.46025 3.6665 8.83335 4.0396 8.83335 4.49984C8.83335 4.96007 8.46025 5.33317 8.00002 5.33317C7.53979 5.33317 7.16669 4.96007 7.16669 4.49984C7.16669 4.0396 7.53979 3.6665 8.00002 3.6665Z" fill="rgb(46,100,220)" fill-rule="evenodd" />
            <path id="Vector 15" d="M8.16667 11.3332L8.16667 6.6665L7.83333 6.6665L7.5 6.6665" fill-rule="nonzero" stroke="rgb(46,100,220)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" />
            <path id="Vector 16" d="M7 11.3335L9.33333 11.3335" stroke="rgb(46,100,220)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" />
          </svg>
          <input v-model="filters.tripRatio" type="number" class="filter-input" placeholder="%" />
        </div>
      
        <div class="filter-group">
          <label class="filter-label">员工</label>
          <input v-model="filters.employee" type="text" class="filter-input filter-input--wide" placeholder="Eslam wx1423450" />
        </div>
      
        <div class="filter-group filter-group--date">
          <label class="filter-label required"><span style="color: rgba(244, 33, 33, 1);">*</span> 时间段</label>
          <div class="date-range">
            <div class="date-input-wrapper" @click="showStartCalendar = !showStartCalendar; showEndCalendar = false">
              <input type="text" :value="filters.startDate" readonly class="filter-input date-input" placeholder="Insert date" />
              <span class="cal-icon">📅</span>
            </div>
            <span class="date-sep">›</span>
            <div class="date-input-wrapper" @click="showEndCalendar = !showEndCalendar; showStartCalendar = false">
              <input type="text" :value="filters.endDate" readonly class="filter-input date-input" placeholder="Insert date" />
              <span class="cal-icon">📅</span>
            </div>
          </div>
      
          <!-- Calendar Popup -->
          <div v-if="showStartCalendar || showEndCalendar" class="calendar-popup">
            <div class="cal-header">
              <button class="cal-nav" @click="prevMonth">‹</button>
              <span class="cal-title">{{ calendarMonthLabel }}</span>
              <button class="cal-nav" @click="nextMonth">›</button>
            </div>
            <div class="cal-grid">
              <div v-for="d in ['SUN','MON','TUE','WED','THU','FRI','SAT']" :key="d" class="cal-day-header">{{ d }}</div>
              <div v-for="(day, i) in calendarDays" :key="i"
                class="cal-day"
                :class="{
                  'cal-day--empty': !day,
                  'cal-day--today': day && isToday(day),
                  'cal-day--selected': day && isSelected(day),
                  'cal-day--in-range': day && isInRange(day)
                }"
                @click="day && selectDate(day)">
                {{ day ? day.getDate() : '' }}
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="dashboard">
      <!-- Search / Reset Buttons -->
      <div class="action-bar">
      <button class="btn-search" @click="applySearch">搜索</button>
      <button class="btn-reset" @click="resetFilters">重置</button>
      </div>
      
      <!-- KPI Cards -->
      <div class="kpi-row">
      <div class="kpi-card">
        <div class="kpi-content">
          <div>
            <div class="kpi-label">员工总数</div>
            <div class="kpi-value">{{ formatNumber(stats.totalEmployees) }}</div>
          </div>
          <div class="kpi-icon">
            <img src="/319061cbbb8de36e61556bd95eb321bb" alt="">
          </div>
        </div>
      </div>
      <div class="kpi-card">
        <div class="kpi-content">
          <div>
            <div class="kpi-label">出差</div>
            <div class="kpi-value">{{ formatNumber(stats.onTrip) }}</div>
          </div>
          <div class="kpi-icon kpi-icon2">
            <img src="14bfd29038d348569fe0f02c8257de80" alt="">
          </div>
        </div>
      </div>
      <div class="kpi-card kpi-card--plain">
        <div class="kpi-label">平均出差天数</div>
        <div class="kpi-value">{{ stats.avgDays }}天</div>
      </div>
      <div class="kpi-card kpi-card--plain">
        <div class="kpi-label">平均出差比例</div>
        <div class="kpi-value">{{ stats.avgRatio }}%</div>
      </div>
      </div>
      
      <!-- View Toggle -->
      <div class="view-toggle">
      <button :class="['toggle-btn', activeView === 'dept' ? 'toggle-btn--active' : '']" @click="setView('dept')">按部门</button>
      <button :class="['toggle-btn', activeView === 'emp' ? 'toggle-btn--active' : '']" @click="setView('emp')">按员工</button>
      </div>
      
      <!-- Table -->
      <div class="table-wrapper">
      <!-- Department View -->
      <table v-if="activeView === 'dept'" class="data-table">
        <thead>
          <tr>
            <th class="col-n">N</th>
            <th class="col-l2">L2</th>
            <th class="col-l3">L3</th>
            <th class="col-num">员工总数</th>
            <th class="col-num">平均出差天数</th>
            <th class="col-num">出差比例</th>
          </tr>
        </thead>
        <!-- <tbody>
          <tr v-for="(row, index) in paginatedDeptData" :key="index">
            <td class="col-n">{{ (currentPage - 1) * pageSize + index + 1 }}</td>
            <td class="col-l2"><a href="#" class="link" @click.prevent="drillDown('l2', row.l2)">{{ row.l2 }}</a></td>
            <td class="col-l3"><a href="#" class="link" @click.prevent="drillDown('l3', row.l3)">{{ row.l3 }}</a></td>
            <td class="col-num">{{ row.totalEmployees }}</td>
            <td class="col-num">{{ row.avgDays }}</td>
            <td class="col-num">{{ row.ratio }}%</td>
          </tr>
        </tbody> -->
        <tbody>
          <tr v-for="(row, index) in deptTableData" :key="index">
            <td class="col-n">{{ (currentPage - 1) * pageSize + index + 1 }}</td>
            <td class="col-l2"><a href="#" class="link" @click.prevent="drillDown('l2', row.L2_dept)">{{ row.L2_dept }}</a></td>
            <td class="col-l3"><a href="#" class="link" @click.prevent="drillDown('l3', row.L3_dept)">{{ row.L3_dept }}</a></td>
            <td class="col-num">{{ row.totalEmployee }}</td>
            <td class="col-num">{{ row.avgBtDays }}</td>
            <td class="col-num">{{ row.BTRation }}%</td>
          </tr>
        </tbody>
      </table>
      
      <!-- Employee View -->
      <table v-else class="data-table">
        <thead>
          <tr>
            <th class="col-n">N</th>
            <th class="col-name">姓名</th>
            <th class="col-l2">L2</th>
            <th class="col-l3">L3</th>
            <th class="col-num">累计出差天数</th>
            <th class="col-num">出差比例</th>
          </tr>
        </thead>
        <!-- <tbody>
          <tr v-for="(row, index) in paginatedEmpData" :key="index">
            <td class="col-n">{{ (currentPage - 1) * pageSize + index + 1 }}</td>
            <td class="col-name">{{ row.name }}</td>
            <td class="col-l2">{{ row.l2 }}</td>
            <td class="col-l3">{{ row.l3 }}</td>
            <td class="col-num">{{ row.totalDays }}</td>
            <td class="col-num">{{ row.ratio }}%</td>
          </tr> -->
          <tbody>
            <tr v-for="(row, index) in empTableData" :key="index">
              <td class="col-n">{{ (currentPage - 1) * pageSize + index + 1 }}</td>
              <td class="col-name">{{ row.employee_name }} {{ row.employee_number }}</td>
              <td class="col-l2">{{ row.L2_dept }}</td>
              <td class="col-l3">{{ row.L3_dept }}</td>
              <td class="col-num">{{ row.btdays }}</td>
              <td class="col-num">{{ row.btratio }}%</td>
            </tr>
          </tbody>
      </table>
      </div>
      
      <!-- Pagination -->
      <div class="pagination-bar">
        <div class="pagination-left">
          <span class="pagination-text">共 {{ totalItems }} 条</span>
          <select v-model="pageSize" class="size-select" @change="handlePageChange(1)">
            <option :value="10">10</option>
            <option :value="20">20</option>
            <option :value="50">50</option>
          </select>
        </div>
        <div class="pagination-right">
      
          <button class="page-box" :disabled="currentPage === 1" @click="handlePageChange(currentPage - 1)">...</button>
          
          <button 
            v-for="page in totalPages" 
            :key="page"
            :class="['page-box', { 'page-box--active': currentPage === page }]"
            @click="handlePageChange(page)"
          >
            {{ page }}
          </button>
          
          <button class="page-box" :disabled="currentPage >= totalPages" @click="handlePageChange(currentPage + 1)">...</button>
        </div>
      </div>
      
      <!-- Popup Modal (when clicking dept link) -->
      <div v-if="showPopup" class="modal-overlay" @click.self="closePopup">
      <div class="modal">
        <div class="modal-header">
          <h3 class="modal-title">{{ popupTitle }}</h3>
          <button class="modal-close" @click="closePopup">✕</button>
        </div>
        <div class="modal-body">
          <table class="data-table">
            <thead>
              <tr>
                <th></th>
                <th>姓名</th>
                <th>职位</th>
                <th>L2</th>
                <th>L3</th>
                <th>地区部天数</th>
                <th>累计出差天数</th>
                <th>出差比率</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(row, i) in paginatedPopupData" :key="i">
                <td>{{ (popupCurrentPage - 1) * popupPageSize + i + 1 }}</td>
                <td>{{ row.employee_name }} {{ row.employee_number }}</td>
                <td class="bold-cell">{{ row.title || '' }}</td>
                <td>{{ row.L2_dept }}</td>
                <td>{{ row.L3_dept }}</td>
                <td>{{ row.btdays || '' }}</td>
                <td>{{ row.totalDays || row.btdays }}</td>
                <td>{{ row.btratio || row.BTRation || '' }}%</td>
              </tr>
            </tbody>
          </table>
          <div class="pagination-bar" style="border-top: none; padding-top: 1.5vw;">
            <div class="pagination-left">
              <span class="pagination-text">共 {{ popupTotalItems }} 条</span>
              <select v-model="popupPageSize" class="size-select" @change="popupCurrentPage = 1; fetchPopupData()">
                <option :value="10">10</option>
                <option :value="20">20</option>
                <option :value="50">50</option>
              </select>
              <span class="pagination-text">条/页</span>
            </div>
      
            <div class="pagination-right">
              <button class="page-box" :disabled="popupCurrentPage === 1" @click="popupCurrentPage--; fetchPopupData()">
                <svg width="0.8em" height="0.8em" viewBox="0 0 16 16" fill="currentColor"><path fill-rule="evenodd" d="M11.354 1.646a.5.5 0 0 1 0 .708L5.707 8l5.647 5.646a.5.5 0 0 1-.708.708l-6-6a.5.5 0 0 1 0-.708l6-6a.5.5 0 0 1 .708 0z"/></svg>
              </button>
              
              <button 
                v-for="page in popupTotalPages" 
                :key="page"
                :class="['page-box', { 'page-box--active': popupCurrentPage === page }]"
                @click="popupCurrentPage = page; fetchPopupData()"
              >
                {{ page }}
              </button>
              
              <button class="page-box" :disabled="popupCurrentPage >= popupTotalPages" @click="popupCurrentPage++; fetchPopupData()">
                <svg width="0.8em" height="0.8em" viewBox="0 0 16 16" fill="currentColor"><path fill-rule="evenodd" d="M4.646 1.646a.5.5 0 0 1 .708 0l6 6a.5.5 0 0 1 0 .708l-6 6a.5.5 0 0 1-.708-.708L10.293 8 4.646 2.354a.5.5 0 0 1 0-.708z"/></svg>
              </button>
            </div>
          </div>
        </div>
      </div>
      </div>
      </div>
        </div>
      </template>
      
      <script>
        // Mock data for the tables (We will replace this in Phase 2)
        const TITLES = ['HR Director', 'Promoter', 'Sales', 'IT', 'Admin', 'Cloud Computing', 'Customer Support', 'HR Assistant', 'IT Support', 'Front End Developer'];
        const NAMES = ['Alice Ahmed', 'Bob Chen', 'Sara Liu', 'John Park', 'Mia Zhang', 'Omar Hassan', 'Lily Wang', 'Tom Kim', 'Eva Brown', 'Leo Zhao'];
        const L2S = ['Sales', 'Marketing', 'Human Resources', 'Finance'];
        const L3S = ['Sales', 'Marketing', 'Human Resources', 'Finance'];
        
        function generateEmpData(count) {
          const arr = [];
          for (let i = 0; i < count; i++) {
            arr.push({
              name: NAMES[i % NAMES.length] + ' ' + String(47510 + i).padStart(7, '0'),
              title: TITLES[i % TITLES.length],
              l2: L2S[i % L2S.length],
              l3: L3S[(i + 1) % L3S.length],
              regionDays: (i % 10) + 1,
              totalDays: (i % 10),
              ratio: (i % 10),
            });
          }
          return arr;
        }
        
        const DEPT_DATA_RAW = []; 
        const EMP_DATA_RAW = generateEmpData(120);
        
        export default {
          name: 'BusinessTripDashboard',
          data() {
            return {
              deptTableData: [],
            empTableData: [],
            serverTotalItems: 0,
      deptTotalItems: 0,
      empTotalItems: 0,
              activeView: 'dept',
              deptMapping: {}, 
              filters: {
                l2: '',
                l3: '',
                regionDays: '',
                tripRatio: '',
                employee: '',
                startDate: '',
                endDate: '',
              },
              appliedFilters: {
                l2: '',
                l3: '',
                regionDays: '',
                tripRatio: '',
                employee: '',
              },
              currentPage: 1,
              pageSize: 10,
              showStartCalendar: false,
              showEndCalendar: false,
              calendarYear: new Date().getFullYear(),
              calendarMonth: new Date().getMonth(),
              showPopup: false,
              popupTitle: '',
              popupRawData: [],
              popupCurrentPage: 1,
              popupPageSize: 10,
              popupServerTotalItems: 0,
              popupDrillType: '',
              popupDrillValue: '',
              stats: {
                totalEmployees: 0,
                onTrip: 0,
                avgDays: 0,
                avgRatio: 0,
              }
            };
          },
          computed: {
            l2Options() {
              return Object.keys(this.deptMapping);
            },
            l3Options() {
      if (this.filters.l2) {
        return this.deptMapping[this.filters.l2] || [];
      }
      // If no L2 is selected, return all unique L3s
      const allL3s = [];
      Object.values(this.deptMapping).forEach(l3Array => {
        if (l3Array) {
          l3Array.forEach(l3 => {
            if (!allL3s.includes(l3)) {
              allL3s.push(l3);
            }
          });
        }
      });
      return allL3s;
    },
        
            popupTotalItems() {
      return this.popupServerTotalItems || 0;
    },
            popupTotalPages() {
              return Math.max(1, Math.ceil(this.popupTotalItems / this.popupPageSize));
            },
            paginatedPopupData() {
      return this.popupRawData;
    },
            calendarMonthLabel() {
              const months = ['January','February','March','April','May','June','July','August','September','October','November','December'];
              return `${months[this.calendarMonth]} ${this.calendarYear}`;
            },
            calendarDays() {
              const firstDay = new Date(this.calendarYear, this.calendarMonth, 1).getDay();
              const daysInMonth = new Date(this.calendarYear, this.calendarMonth + 1, 0).getDate();
              const days = [];
              for (let i = 0; i < firstDay; i++) days.push(null);
              for (let d = 1; d <= daysInMonth; d++) days.push(new Date(this.calendarYear, this.calendarMonth, d));
              return days;
            },
            
            // Fallback computed properties for the tables until Phase 2
            filteredDeptData() { return DEPT_DATA_RAW; },
            filteredEmpData() { return EMP_DATA_RAW; },
            paginatedDeptData() {
              const start = (this.currentPage - 1) * this.pageSize;
              return this.filteredDeptData.slice(start, start + this.pageSize);
            },
            paginatedEmpData() {
              const start = (this.currentPage - 1) * this.pageSize;
              return this.filteredEmpData.slice(start, start + this.pageSize);
            },
            totalItems() {
      return this.activeView === 'dept' ? (this.deptTotalItems || this.serverTotalItems || 0) : (this.empTotalItems || this.serverTotalItems || 0);
    },
            totalPages() {
              return Math.max(1, Math.ceil(this.totalItems / this.pageSize));
            }
          },
          watch: {
            'filters.l2'(newValue, oldValue) {
              if (newValue !== oldValue) {
                if (newValue && this.filters.l3) {
                   const validL3s = this.deptMapping[newValue] || [];
                   if (!validL3s.includes(this.filters.l3)) {
                      this.filters.l3 = '';
                   }
                }
              }
            },
            'filters.l3'(newValue, oldValue) {
              if (newValue !== oldValue && newValue) {
                for (const [l2, l3Array] of Object.entries(this.deptMapping)) {
                  if (l3Array && l3Array.includes(newValue)) {
                     if (this.filters.l2 !== l2) {
                       this.filters.l2 = l2;
                     }
                     break;
                  }
                }
              }
            }
          },
          methods: {
            initDefaultDates() {
              const today = new Date();
              const lastMonth = new Date();
              lastMonth.setMonth(today.getMonth() - 1);
        
              const formatDate = (date) => {
                const y = date.getFullYear();
                const m = String(date.getMonth() + 1).padStart(2, '0');
                const d = String(date.getDate()).padStart(2, '0');
                return `${y}-${m}-${d}`;
              };
        
              this.filters.startDate = formatDate(lastMonth);
              this.filters.endDate = formatDate(today);
            },
        
            async fetchDepartments() {
            const API_URL = '/deptfilter'; 
            
            // The exact payload your backend developer requested!
            const payload = {
              l2_dept: "NULL"
            };
      
            try {
              const response = await fetch(API_URL, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload),
                credentials: 'include' 
              }); 
      
              if (!response.ok) {
                const errorDetails = await response.text();
                console.error("API 1 Rejected. Status:", response.status, "Details:", errorDetails);
                return; 
              }
      
              const resData = await response.json();
              
              // Map the response exactly as before
              if (resData.code === 200 && Array.isArray(resData.list)) {
                const mapping = {};
                
                resData.list.forEach(item => {
                  const l2 = item.l2_department_cn_name;
                  const l3 = item.l3_department_cn_name;
                  
                  if (l2) {
                    if (!mapping[l2]) {
                      mapping[l2] = [];
                    }
                    if (l3 && !mapping[l2].includes(l3)) {
                      mapping[l2].push(l3);
                    }
                  }
                });
                
                this.deptMapping = mapping;
              }
            } catch (error) {
              console.error("Failed to load departments:", error);
            }
          },
            async fetchKPIs() {
              const API_URL = '/valueboxes';
              const payload = {
                start_date: this.filters.startDate || null,
                end_date: this.filters.endDate || null,
                l2_dept: this.filters.l2 || null,
                l3_dept: this.filters.l3 || null,
                employee_name: this.filters.employee || null,
                max_trip_days: this.filters.regionDays ? Number(this.filters.regionDays) : null,
                max_trip_ratio: this.filters.tripRatio ? Number(this.filters.tripRatio) : null
              };
        
              try {
                const response = await fetch(API_URL, {
                  method: 'POST',
                  headers: { 'Content-Type': 'application/json' },
                  body: JSON.stringify(payload),
                  credentials: 'include',
                  
                });
                const data = await response.json();
        
                if (data.code === 200 && data.list && data.list.length > 0) {
                  const kpiData = data.list[0];
                  this.stats.totalEmployees = kpiData.box1_total_employees || 0;
                  this.stats.onTrip = kpiData.box2_traveling_employees || 0;
                  this.stats.avgDays = kpiData.box3_avg_trip_days || 0;
                  this.stats.avgRatio = kpiData.box4_avg_trip_ratio_pct || 0;
                }
              } catch (error) {
                console.error("Failed to load KPIs:", error);
              }
            },
      
            
            async fetchTableData() {
      const payload = {
        start_date: this.filters.startDate || null,
        end_date: this.filters.endDate || null,
        l2_dept: this.filters.l2 ? this.filters.l2 : "NULL",
        l3_dept: this.filters.l3 || null,
        employee_name: this.filters.employee || null,
        max_trip_days: this.filters.regionDays ? Number(this.filters.regionDays) : null,
        max_trip_ratio: this.filters.tripRatio ? Number(this.filters.tripRatio) : null,
        pageNum: this.currentPage,
        pageSize: this.pageSize
      };

      try {
        // Fetch both views concurrently but don't await the employee view if we're on dept view
        const deptPromise = fetch('/deptview', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload),
          credentials: 'include'
        }).then(r => r.json());

        const empPromise = fetch('/employeeview', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload),
          credentials: 'include'
        }).then(r => r.json());

        if (this.activeView === 'dept') {
            const data = await deptPromise;
            if (data.code === 200) {
               this.deptTableData = data.list || [];
               this.serverTotalItems = data.total || 0;
            }
            empPromise.then(data => {
               if (data.code === 200) {
                  this.empTableData = data.list || [];
                  this.empTotalItems = data.total || 0; // Store separately for employee view
               }
            }).catch(e => console.error("Employee view pre-fetch failed", e));
        } else {
            const data = await empPromise;
            if (data.code === 200) {
               this.empTableData = data.list || [];
               this.serverTotalItems = data.total || 0;
            }
            deptPromise.then(data => {
               if (data.code === 200) {
                  this.deptTableData = data.list || [];
                  this.deptTotalItems = data.total || 0; // Store separately
               }
            }).catch(e => console.error("Dept view pre-fetch failed", e));
        }
      } catch (error) {
        console.error("Failed to load table data:", error);
      }
    },

    handlePageChange(newPage) {
            this.currentPage = newPage;
            this.fetchTableData(); // Ask backend for the new page
          },
      
          // Update existing methods to call the table fetch
          applySearch() {
            this.appliedFilters = { ...this.filters };
            this.currentPage = 1;
            this.showStartCalendar = false;
            this.showEndCalendar = false;
            
            this.fetchKPIs();
            this.fetchTableData(); // Added!
          },
      
          setView(view) {
      if (this.activeView !== view) {
         this.activeView = view;
         this.currentPage = 1;

         // Update total items to the pre-fetched count if available
         if (view === 'dept') {
            this.serverTotalItems = this.deptTotalItems;
         } else {
            this.serverTotalItems = this.empTotalItems;
         }

         // Only fetch if we don't have the data already (it might still be loading, but we initiated it)
         if (view === 'dept' && (!this.deptTableData || this.deptTableData.length === 0)) {
            this.fetchTableData();
         } else if (view === 'emp' && (!this.empTableData || this.empTableData.length === 0)) {
            this.fetchTableData();
         }
      }
    },
        
            resetFilters() {
              const oldStart = this.filters.startDate;
              const oldEnd = this.filters.endDate;
              
              this.filters = { l2: '', l3: '', regionDays: '', tripRatio: '', employee: '', startDate: oldStart, endDate: oldEnd };
              this.appliedFilters = { l2: '', l3: '', regionDays: '', tripRatio: '', employee: '' };
              this.currentPage = 1;
              
              this.fetchKPIs(); 
            },
        
            formatNumber(n) {
              return n ? n.toLocaleString() : '0';
            },
            prevMonth() {
              if (this.calendarMonth === 0) { this.calendarMonth = 11; this.calendarYear--; }
              else this.calendarMonth--;
            },
            nextMonth() {
              if (this.calendarMonth === 11) { this.calendarMonth = 0; this.calendarYear++; }
              else this.calendarMonth++;
            },
            isToday(date) {
              const t = new Date();
              return date.getFullYear() === t.getFullYear() && date.getMonth() === t.getMonth() && date.getDate() === t.getDate();
            },
            isSelected(date) {
              const fmt = d => `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
              const s = fmt(date);
              return s === this.filters.startDate || s === this.filters.endDate;
            },
            isInRange(date) {
              if (!this.filters.startDate || !this.filters.endDate) return false;
              const fmt = d => `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
              return fmt(date) > this.filters.startDate && fmt(date) < this.filters.endDate;
            },
            selectDate(date) {
              const fmt = d => `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
              const s = fmt(date);
              if (this.showStartCalendar) {
                this.filters.startDate = s;
                this.showStartCalendar = false;
              } else if (this.showEndCalendar) {
                this.filters.endDate = s;
                this.showEndCalendar = false;
              }
            },
            async fetchPopupData() {
      const payload = {
        start_date: this.filters.startDate || null,
        end_date: this.filters.endDate || null,
        l2_dept: this.popupDrillType === 'l2' ? this.popupDrillValue : (this.filters.l2 ? this.filters.l2 : "NULL"),
        l3_dept: this.popupDrillType === 'l3' ? this.popupDrillValue : null,
        employee_name: this.filters.employee || null,
        max_trip_days: this.filters.regionDays ? Number(this.filters.regionDays) : null,
        max_trip_ratio: this.filters.tripRatio ? Number(this.filters.tripRatio) : null,
        pageNum: this.popupCurrentPage,
        pageSize: this.popupPageSize
      };

      try {
        const response = await fetch('/employeeview', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload),
          credentials: 'include'
        });
        const data = await response.json();

        if (data.code === 200) {
           this.popupRawData = data.list || [];
           this.popupServerTotalItems = data.total || 0;
        }
      } catch (error) {
         console.error("Popup fetch failed", error);
      }
    },

    async drillDown(type, value) {
      this.popupTitle = `${value} — 员工详情`;
      this.popupCurrentPage = 1;
      this.popupDrillType = type;
      this.popupDrillValue = value;
      this.showPopup = true;
      await this.fetchPopupData();
    },
            closePopup() {
              this.showPopup = false;
            }
          },
          async mounted() {
            this._outsideClickHandler = (e) => {
              var dateGroup = this.$el ? this.$el.querySelector('.filter-group--date') : null;
              if (dateGroup && !dateGroup.contains(e.target)) {
                this.showStartCalendar = false;
                this.showEndCalendar = false;
              }
            };
            document.addEventListener('click', this._outsideClickHandler);
        
            this.initDefaultDates();
            await this.fetchDepartments();
            await this.fetchKPIs(); 
            this.fetchTableData();
          },
          beforeDestroy() {
            document.removeEventListener('click', this._outsideClickHandler);
          }
        }
        </script>
      
      <style scoped>
      * { box-sizing: border-box; margin: 0; padding: 0; }
      
      .dashboard {
        font-family: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
        background: linear-gradient(to left, rgba(245, 230, 222, 1), rgba(233, 243, 255, 1));
        min-height: 100vh;
        padding: 1.2vw 1.67vw;
        font-size: 0.85vw;
        color: #333;
        position: relative;
      }
      
      /* ───── Filter Bar ───── */
      .filter-bar {
          display: flex;
          align-items: center;
          flex-wrap: wrap;
          gap: 0.6vw 1.2vw;
          background: rgba(250, 216, 199, 0.2);
          position: relative;
          border-bottom: .01vw solid #8080804f;
          justify-content: space-between;
          padding: 0 1.67vw;
          min-height: 4.88vw;
      }
      
      .filter-group {
        display: flex;
        align-items: center;
        gap: 0.52vw;
      }
      
      .filter-group--date {
        position: relative;
      }
      
      .filter-label {
          font-size: 1.04vw;
          color: rgba(43, 61, 101, 1);
          font-weight: 600;
          white-space: nowrap;
      }
      
      .filter-label.required { color: rgba(43, 61, 101, 1);; }
      
      .filter-select,
      .filter-input {
        padding: 0 0.6vw;
        border: 0.07vw solid #ccc;
        border-radius: 0.3vw;
        background: #fff;
        font-size: 0.78vw;
        color: #333;
        outline: none;
        cursor: pointer;
        width: 8.33vw;
        padding-top: .83vw;
          padding-left: .83vw;
          padding-right: .62vw;
          padding-bottom: .62vw;
          border-radius: .83vw;
          height: 2.5vw;
          color: #333;
      }
      .filter-select option{
        color: rgba(43, 61, 101, 1);
      }
      
      .filter-select:focus,
      .filter-input:focus { border-color: #e8622a; }
      .filter-select:disabled{
          cursor: not-allowed;
         }
      
      .filter-select--wide { min-width: 8vw; }
      .filter-input--wide { min-width: 8vw; }
      
      .date-range {
        display: flex;
        align-items: center;
        gap: 0.4vw;
      }
      
      .date-input-wrapper {
        position: relative;
        cursor: pointer;
      }
      
      .date-input {
        padding-right: 2vw;
        min-width: 7.5vw;
        cursor: pointer;
      }
      
      .cal-icon {
        position: absolute;
        right: 0.4vw;
        top: 50%;
        transform: translateY(-50%);
        font-size: 0.85vw;
        pointer-events: none;
      }
      
      .date-sep {
        color: #e8622a;
        font-size: 1vw;
        font-weight: bold;
      }
      
      /* Calendar popup */
      .calendar-popup {
        position: absolute;
        top: 2.6vw;
        right: 0;
        background: #fff;
        border: 0.07vw solid #ddd;
        border-radius: 0.5vw;
        padding: 0.7vw;
        z-index: 100;
        box-shadow: 0 0.3vw 1.5vw rgba(0,0,0,0.12);
        min-width: 14vw;
      }
      
      .cal-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 0.5vw;
      }
      
      .cal-nav {
        background: none;
        border: none;
        font-size: 1vw;
        cursor: pointer;
        color: #e8622a;
        padding: 0 0.3vw;
      }
      
      .cal-title {
        font-size: 0.8vw;
        font-weight: 600;
        color: #333;
      }
      
      .cal-grid {
        display: grid;
        grid-template-columns: repeat(7, 1fr);
        gap: 0.1vw;
      }
      
      .cal-day-header {
        font-size: 0.6vw;
        text-align: center;
        color: #999;
        padding: 0.2vw 0;
        font-weight: 600;
      }
      
      .cal-day {
        font-size: 0.68vw;
        text-align: center;
        padding: 0.25vw;
        border-radius: 50%;
        cursor: pointer;
        color: #333;
        aspect-ratio: 1;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: background 0.15s;
      }
      
      .cal-day:hover { background: #fde8df; }
      .cal-day--empty { cursor: default; background: none !important; }
      .cal-day--today { color: #e8622a; font-weight: 700; }
      .cal-day--selected { background: #e8622a !important; color: #fff !important; }
      .cal-day--in-range { background: #fde8df; }
      
      /* ───── Action Bar ───── */
      .action-bar {
        display: flex;
        justify-content: center;
        gap: 1vw;
        margin: 1vw 0 1.5vw;
      }
      
      .btn-search {
        background: #e8622a;
          color: #fff;
          border: none;
          border-radius: 0.3vw;
          padding: 0.5vw 2.5vw;
          font-size: 1.04vw;
          font-weight: 600;
          cursor: pointer;
          transition: background 0.2s;
          width: 10.21vw;
          height: 2.71vw;
      }
      
      .btn-reset {
        color: #555;
        border: 0.07vw solid #ccc;
        border-radius: 0.3vw;
        padding: 0.5vw 2.5vw;
        font-size: 1.04vw;
        font-weight: 600;
        cursor: pointer;
        transition: background 0.2s;
        width: 10.21vw;
        height: 2.71vw;
        background: linear-gradient(
        to bottom,
        rgba(248, 246, 246, 0),
        rgba(182, 182, 182, 0.5)
      );
      }
      
      
      /* ───── KPI Cards ───── */
      .kpi-row {
        display: flex;
        justify-content: space-between;
        margin-bottom: 1.5vw;
      }
      
      .kpi-card {
        background: #fff;
        border-radius: 0.6vw;
        padding: 1.2vw 1.4vw;
        box-shadow: 0 6px 12px rgba(0, 0, 0, 0.2), 0 1px 12px rgba(0, 0, 0, 0.2);
        width: 20.31vw;
        height: 9.64vw;
        display: flex;
      }
      
      .kpi-card--plain { 
        display: flex;
        flex-direction: column;
        text-align: center;
        justify-content: center;
       }
      
      .kpi-content {
        display: flex;
        justify-content: space-between;
        align-items: center;
        width: 100%;
      }
      
      .kpi-label {
        font-size: 1.25vw;
        font-weight: 600;
        color: rgba(90, 79, 79, 1);
        margin-bottom: 0.5vw;
      }
      
      .kpi-value {
          font-size: 2.5vw;
          font-weight: 700;
          color: rgba(43, 61, 101, 1);
      }
      
      .kpi-icon { 
      width: 4.17vw;
      height: 4.17vw;
       }
       .kpi-icon img{
        width: 100%;
        height: 100%;
       }
       .kpi-icon2{
        width: 3.39vw;
        height: 3.39vw;
       }
       .kpi-icon2 img{
        width: 100%;
        height: 100%;
       }
      
      /* ───── View Toggle ───── */
      .view-toggle {
        display: flex;
        gap: 1.04vw;
        margin-bottom: 0.8vw;
      }
      
      .toggle-btn {
        padding: 0.4vw 1.2vw;
        border-radius: 0.3vw;
        border: 0.07vw solid #ccc;
        cursor: pointer;
        color: #555;
        transition: all 0.15s;
        width: 9vw;
          height: 2.45vw;
          background: transparent;
          font-size: 1.04vw;
          font-weight: 600;
      }
      
      .toggle-btn--active {
        border-color: #e8622a;
        color: #e8622a;
      }
      
      /* ───── Table ───── */
      .table-wrapper {
        background: #fff;
        border-radius: 0.6vw;
        overflow: hidden;
        box-shadow: 0 0.1vw 0.4vw rgba(0,0,0,0.05);
      }
      
      .data-table {
        width: 100%;
        border-collapse: collapse;
        font-size: 0.8vw;
        table-layout: fixed;
      }
      
      .data-table thead tr { background: #dce6f7; }
      
      .data-table th,
      .data-table td {
        padding: 0.8vw 1vw;
        text-align: left;
        color: #333;
        border-bottom: 0.06vw solid #eaecf0;
        border-right: 0.06vw solid #dde2ea;
        white-space: nowrap;
      }
      
      .data-table th:last-child,
      .data-table td:last-child { border-right: none; }
      
      .data-table th {
        font-weight: 600;
        border-right-color: #c5cedc;
      }
      
      .data-table tbody tr:last-child td { border-bottom: none; }
      
      .col-n    { width: 5%; text-align: center; }
      .col-l2   { width: 22%; }
      .col-l3   { width: 22%; }
      .col-name { width: 25%; }
      .col-num  { width: 17%; text-align: center; }
      
      .link {
        color: #2563eb;
        text-decoration: none;
        background: none;
        display: inline;
      }
      .link:hover { text-decoration: underline; }
      
      .bold-cell { font-weight: 600; }
      
      /* ───── Pagination ───── */
      .pagination-bar {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 1vw 0; /* Removed the white background to match the floating style in the image */
        font-size: 0.85vw;
      }
      
      .pagination-left {
        display: flex;
        align-items: center;
        gap: 0.5vw;
      }
      
      .pagination-text {
        color: rgba(43, 61, 101, 0.8);
      }
      
      /* The pill-shaped dropdown */
      .size-select {
        border: 0.07vw solid #e4e7ed;
        border-radius: 1vw; /* Makes it pill-shaped */
        padding: 0.2vw 1.5vw 0.2vw 0.8vw;
        font-size: 0.85vw;
        color: rgba(43, 61, 101, 1);
        outline: none;
        background: #fff;
        cursor: pointer;
        height: 1.8vw;
      }
      
      .pagination-right {
        display: flex;
        align-items: center;
        gap: 0.4vw;
      }
      
      /* The square page buttons */
      .page-box {
        min-width: 1.8vw;
        height: 1.8vw;
        display: flex;
        align-items: center;
        justify-content: center;
        background: transparent;
        border: 0.07vw solid #e4e7ed;
        border-radius: 0.2vw;
        cursor: pointer;
        font-size: 0.85vw;
        color: rgba(43, 61, 101, 0.8);
        transition: all 0.2s;
        padding: 0 0.4vw;
      }
      
      .page-box:hover:not(:disabled) {
        border-color: #e8622a;
        color: #e8622a;
      }
      
      /* Disabled state for arrows */
      .page-box:disabled {
        color: #c0c4cc;
        cursor: not-allowed;
        background: #f5f7fa;
        border-color: #ebeef5;
      }
      
      /* Active page number */
      .page-box--active {
        background: #fff;
        font-weight: 600;
        color: rgba(43, 61, 101, 1);
        border-color: #dcdfe6; 
      }
      
      
      /* ───── Modal ───── */
      .modal-overlay {
        position: fixed;
        inset: 0;
        background: rgba(0,0,0,0.35);
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 999;
      }
      
      .modal {
        background: #fff;
        border-radius: 0.8vw;
        width: 80vw;
        max-height: 85vh;
        overflow: hidden;
        display: flex;
        flex-direction: column;
        box-shadow: 0 1vw 3vw rgba(0,0,0,0.2);
      }
      
      .modal-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 1vw 1.5vw;
        border-bottom: 0.07vw solid #eee;
      }
      
      .modal-title {
        font-size: 1vw;
        font-weight: 700;
        color: #1a1a2e;
      }
      
      .modal-close {
        background: none;
        border: none;
        font-size: 1vw;
        cursor: pointer;
        color: #999;
        padding: 0.2vw 0.4vw;
        border-radius: 0.2vw;
        transition: background 0.15s;
      }
      
      .modal-close:hover { background: #f0f0f0; color: #333; }
      
      .modal-body {
        overflow-y: auto;
        padding: 1vw 1.5vw;
        flex: 1;
      }
      
      .modal-pagination {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 0.8vw 0 0;
        font-size: 0.78vw;
        color: #666;
      }
      
      /* Responsive breakpoints */
      @media (max-width: 900px) {
        .dashboard { font-size: 12px; padding: 12px 16px; }
        .filter-select, .filter-input { height: 32px; font-size: 12px; }
        .kpi-value { font-size: 24px; }
        .kpi-row { grid-template-columns: repeat(2, 1fr); }
        .data-table th, .data-table td { padding: 10px 12px; font-size: 12px; }
      }
      </style>