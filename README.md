<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Workflow Orchestrator - Big Data Platform</title>
    <style>
        /* 样式保持不变，为了简洁省略 */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: #f8f9fa;
            color: #333;
        }

        .container {
            padding: 20px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 2px solid #e9ecef;
        }

        .header h1 {
            color: #2c3e50;
            font-size: 28px;
            font-weight: 600;
        }

        .action-buttons {
            display: flex;
            gap: 12px;
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s ease;
            font-size: 14px;
        }

        .btn-primary {
            background: #3498db;
            color: white;
        }

        .btn-primary:hover {
            background: #2980b9;
        }

        .btn-success {
            background: #27ae60;
            color: white;
        }

        .btn-success:hover {
            background: #219a52;
        }

        .btn-secondary {
            background: #95a5a6;
            color: white;
        }

        .btn-secondary:hover {
            background: #7f8c8d;
        }

        .btn-danger {
            background: #e74c3c;
            color: white;
        }

        .btn-danger:hover {
            background: #c0392b;
        }

        .btn-sm {
            padding: 6px 12px;
            font-size: 12px;
        }

        .btn-xs {
            padding: 4px 8px;
            font-size: 11px;
        }

        .editor-container {
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            overflow: hidden;
        }

        .editor-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 20px;
            background: #2c3e50;
            color: white;
        }

        .editor-content {
            display: flex;
            height: 70vh;
        }

        .jobs-panel {
            width: 400px;
            background: #f8f9fa;
            border-right: 1px solid #e9ecef;
            padding: 20px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
        }

        .search-section {
            margin-bottom: 20px;
        }

        .search-box {
            display: flex;
            gap: 8px;
            margin-bottom: 12px;
        }

        .search-input {
            flex: 1;
            padding: 10px 12px;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 14px;
        }

        .filter-section {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 16px;
        }

        .filter-btn {
            padding: 6px 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            background: white;
            cursor: pointer;
            font-size: 12px;
            transition: all 0.3s ease;
        }

        .filter-btn.active {
            background: #3498db;
            color: white;
            border-color: #3498db;
        }

        .jobs-list {
            flex: 1;
            overflow-y: auto;
        }

        .job-item {
            padding: 12px;
            border: 1px solid #e9ecef;
            border-radius: 6px;
            margin-bottom: 8px;
            background: white;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .job-item:hover {
            border-color: #3498db;
            background: #f0f8ff;
        }

        .job-item.selected {
            border-color: #27ae60;
            background: #f0fff4;
        }

        .job-checkbox {
            width: 16px;
            height: 16px;
        }

        .job-info {
            flex: 1;
        }

        .job-name {
            font-weight: 600;
            color: #2c3e50;
            font-size: 14px;
            margin-bottom: 4px;
        }

        .job-type {
            font-size: 11px;
            padding: 2px 6px;
            border-radius: 4px;
            font-weight: 500;
            display: inline-block;
        }

        .type-spark {
            background: #e67e22;
            color: white;
        }

        .type-python {
            background: #3498db;
            color: white;
        }

        .type-mv {
            background: #9b59b6;
            color: white;
        }

        .type-tableau {
            background: #2ecc71;
            color: white;
        }

        .pagination {
            display: flex;
            justify-content: center;
            gap: 8px;
            margin-top: 16px;
            padding-top: 16px;
            border-top: 1px solid #e9ecef;
        }

        .page-btn {
            padding: 6px 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            background: white;
            cursor: pointer;
            font-size: 12px;
        }

        .page-btn.active {
            background: #3498db;
            color: white;
            border-color: #3498db;
        }

        .canvas-panel {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
            background: #f8f9fa;
        }

        .batch-container {
            display: flex;
            flex-direction: column;
            gap: 20px;
            max-width: 900px;
            margin: 0 auto;
        }

        .batch-card {
            background: white;
            border-radius: 8px;
            padding: 16px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            border-left: 4px solid #3498db;
        }

        .batch-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px;
            padding-bottom: 12px;
            border-bottom: 1px solid #e9ecef;
        }

        .batch-title {
            font-size: 16px;
            font-weight: 600;
            color: #2c3e50;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .batch-checkbox {
            width: 16px;
            height: 16px;
        }

        .batch-actions {
            display: flex;
            gap: 6px;
        }

        .nodes-container {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .node-card {
            border: 1px solid #e9ecef;
            border-radius: 6px;
            padding: 10px;
            background: #fafafa;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .node-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .node-title {
            font-weight: 600;
            color: #2c3e50;
            font-size: 14px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .node-checkbox {
            width: 16px;
            height: 16px;
        }

        .node-actions {
            display: flex;
            gap: 6px;
            align-items: center;
        }

        .node-status {
            font-size: 11px;
            padding: 4px 8px;
            border-radius: 12px;
            font-weight: 600;
            min-width: 70px;
            text-align: center;
            border: 1px solid;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .status-default {
            background: #ffeb3b;
            color: #8a6d3b;
            border-color: #f0ad4e;
        }

        .status-running { 
            background: #2196f3;
            color: white;
            border-color: #1976d2;
        }
        .status-success { 
            background: #4caf50;
            color: white;
            border-color: #388e3c;
        }
        .status-failed { 
            background: #f44336;
            color: white;
            border-color: #d32f2f;
        }

        .node-params {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            align-items: center;
        }

        .param-item {
            display: flex;
            align-items: center;
            gap: 4px;
            font-size: 12px;
            color: #6c757d;
        }

        .param-label {
            font-weight: 500;
            color: #2c3e50;
        }

        .config-select {
            padding: 3px 6px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 11px;
            background: white;
        }

        .remove-param-btn {
            background: none;
            border: none;
            color: #e74c3c;
            cursor: pointer;
            font-size: 12px;
            padding: 0;
            width: 16px;
            height: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .add-param-section {
            display: flex;
            gap: 6px;
            align-items: center;
            margin-top: 4px;
        }

        .param-type-select {
            padding: 4px 6px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 11px;
        }

        .add-param-btn {
            background: #3498db;
            color: white;
            border: none;
            padding: 4px 8px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 11px;
        }

        .empty-state {
            text-align: center;
            padding: 40px 20px;
            color: #6c757d;
        }

        .empty-state h3 {
            margin-bottom: 8px;
            color: #2c3e50;
            font-size: 16px;
        }

        .empty-state p {
            font-size: 13px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div id="bundleEditorView" class="editor-container">
            <div class="editor-header">
                <h2 id="editorTitle">Workflow Orchestrator</h2>
                <div class="action-buttons">
                    <button class="btn btn-secondary" onclick="selectAllJobs()">
                        Select All Jobs
                    </button>
                    <button class="btn btn-primary" onclick="runSelectedJobs()">
                        Run Selected Jobs
                    </button>
                </div>
            </div>

            <div class="editor-content">
                <div class="jobs-panel">
                    <div class="search-section">
                        <div class="search-box">
                            <input type="text" class="search-input" id="searchInput" 
                                   placeholder="Search for jobs...">
                        </div>
                        <div class="filter-section">
                            <button class="filter-btn active" data-type="all">All</button>
                            <button class="filter-btn" data-type="spark">Spark Job</button>
                            <button class="filter-btn" data-type="python">Python Job</button>
                            <button class="filter-btn" data-type="mv">MV Job</button>
                            <button class="filter-btn" data-type="tableau">Tableau Job</button>
                        </div>
                    </div>

                    <div class="jobs-list" id="jobsList">
                        <!-- Jobs will be populated here -->
                    </div>

                    <div class="pagination" id="pagination">
                        <!-- Pagination will be populated here -->
                    </div>
                </div>

                <div class="canvas-panel">
                    <div id="batchContainer" class="batch-container">
                        <div class="empty-state">
                            <h3>No Job Selected</h3>
                            <p>Select a job from the left panel to view its lineage</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // 扩展的作业数据
        const jobsData = {
            "report1": {
                type: "tableau",
                upstream: ["xxxx1_1.py", "xxxx1_2.py", "xxxx_spark_job_1_1", "xxxx_spark_job_1_2"],
                downstream: [],
                description: "Daily sales dashboard"
            },
            "xxxx1_1.py": {
                type: "python",
                upstream: ["data_prep_1.py"],
                downstream: ["report1"],
                description: "Data transformation script 1.1"
            },
            "xxxx1_2.py": {
                type: "python", 
                upstream: ["data_prep_2.py"],
                downstream: ["report1"],
                description: "Data transformation script 1.2"
            },
            "xxxx_spark_job_1_1": {
                type: "spark",
                upstream: ["spark_etl_1.py"],
                downstream: ["report1"],
                description: "Spark processing job 1.1"
            },
            "xxxx_spark_job_1_2": {
                type: "spark",
                upstream: ["spark_etl_2.py"],
                downstream: ["report1"],
                description: "Spark processing job 1.2"
            },
            "data_prep_1.py": {
                type: "python",
                upstream: [],
                downstream: ["xxxx1_1.py"],
                description: "Data preparation script 1"
            },
            "data_prep_2.py": {
                type: "python",
                upstream: [],
                downstream: ["xxxx1_2.py"],
                description: "Data preparation script 2"
            },
            "spark_etl_1.py": {
                type: "spark",
                upstream: [],
                downstream: ["xxxx_spark_job_1_1"],
                description: "Spark ETL job 1"
            },
            "spark_etl_2.py": {
                type: "spark",
                upstream: [],
                downstream: ["xxxx_spark_job_1_2"],
                description: "Spark ETL job 2"
            }
        };

        const parameterTypes = {
            "date": {
                label: "Date",
                values: ["2024-01-15", "2024-01-16", "2024-01-17", "2024-01-18"],
                type: "select"
            },
            "execution_host": {
                label: "Execution Host",
                values: ["10.238.1.101", "10.238.1.102", "10.238.1.103", "10.238.1.104"],
                type: "select"
            },
            "environment": {
                label: "Environment", 
                values: ["production", "staging", "development"],
                type: "select"
            }
        };

        let currentSelectedJob = null;
        let currentFilter = "all";
        let currentPage = 1;
        const jobsPerPage = 10;
        let selectedJobs = new Set();

        // 存储复制的作业关系
        let duplicatedJobs = {};

        // 初始化页面
        function initializePage() {
            renderJobsList();
            setupEventListeners();
        }

        // 设置事件监听器
        function setupEventListeners() {
            // 搜索框输入事件
            document.getElementById('searchInput').addEventListener('input', function() {
                currentPage = 1;
                renderJobsList();
            });

            // 筛选按钮点击事件
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
                    this.classList.add('active');
                    currentFilter = this.dataset.type;
                    currentPage = 1;
                    renderJobsList();
                });
            });
        }

        // 渲染作业列表
        function renderJobsList() {
            const jobsList = document.getElementById('jobsList');
            const pagination = document.getElementById('pagination');
            
            // 过滤作业
            const searchTerm = document.getElementById('searchInput').value.toLowerCase();
            let filteredJobs = Object.entries(jobsData).filter(([name, job]) => {
                const matchesSearch = name.toLowerCase().includes(searchTerm) || 
                                    job.description.toLowerCase().includes(searchTerm);
                const matchesFilter = currentFilter === 'all' || job.type === currentFilter;
                return matchesSearch && matchesFilter;
            });

            // 分页
            const totalPages = Math.ceil(filteredJobs.length / jobsPerPage);
            const startIndex = (currentPage - 1) * jobsPerPage;
            const paginatedJobs = filteredJobs.slice(startIndex, startIndex + jobsPerPage);

            // 渲染作业列表
            if (paginatedJobs.length === 0) {
                jobsList.innerHTML = '<div class="empty-state"><h3>No Jobs Found</h3><p>Try adjusting your search or filter</p></div>';
            } else {
                jobsList.innerHTML = paginatedJobs.map(([name, job]) => `
                    <div class="job-item ${currentSelectedJob === name ? 'selected' : ''}" onclick="selectJob('${name}')">
                        <div class="job-info">
                            <div class="job-name">${name}</div>
                            <span class="job-type type-${job.type}">${job.type} job</span>
                        </div>
                    </div>
                `).join('');
            }

            // 渲染分页
            if (totalPages <= 1) {
                pagination.innerHTML = '';
            } else {
                let paginationHTML = '';
                for (let i = 1; i <= totalPages; i++) {
                    paginationHTML += `<button class="page-btn ${i === currentPage ? 'active' : ''}" onclick="changePage(${i})">${i}</button>`;
                }
                pagination.innerHTML = paginationHTML;
            }
        }

        // 切换页面
        function changePage(page) {
            currentPage = page;
            renderJobsList();
        }

        // 选择作业
        function selectJob(jobName) {
            currentSelectedJob = jobName;
            renderJobsList();
            renderBatchView(jobName);
        }

        // 选择所有作业
        function selectAllJobs() {
            const allJobs = Object.keys(jobsData);
            selectedJobs = new Set(allJobs);
            renderBatchView(currentSelectedJob);
        }

        // 渲染批次视图
        function renderBatchView(jobName) {
            const batchContainer = document.getElementById('batchContainer');
            const job = jobsData[jobName];
            
            if (!job) return;

            // 获取完整的上下游关系，包括复制的作业
            const fullLineage = getFullLineageWithDuplicates(jobName);
            
            // 按类型分组
            const batches = {};
            
            // 添加上游作业
            fullLineage.upstream.forEach(upJob => {
                const type = jobsData[upJob]?.type;
                if (type) {
                    if (!batches[type]) batches[type] = [];
                    if (!batches[type].includes(upJob)) {
                        batches[type].push(upJob);
                    }
                }
            });
            
            // 添加目标作业
            if (!batches[job.type]) batches[job.type] = [];
            if (!batches[job.type].includes(jobName)) {
                batches[job.type].push(jobName);
            }
            
            // 添加下游作业
            fullLineage.downstream.forEach(downJob => {
                const type = jobsData[downJob]?.type;
                if (type) {
                    if (!batches[type]) batches[type] = [];
                    if (!batches[type].includes(downJob)) {
                        batches[type].push(downJob);
                    }
                }
            });

            // 转换为批次数组
            const batchArray = Object.values(batches);
            
            // 渲染批次
            batchContainer.innerHTML = batchArray.map((jobs, index) => {
                const batchNumber = index + 1;
                return `
                    <div class="batch-card">
                        <div class="batch-header">
                            <div class="batch-title">
                                <input type="checkbox" class="batch-checkbox" onchange="toggleBatchSelection(${index}, this.checked)">
                                Batch ${batchNumber} (${jobs.length})
                            </div>
                        </div>
                        <div class="nodes-container">
                            ${jobs.map(job => {
                                const jobInfo = jobsData[job];
                                const customParams = Object.entries(jobInfo.params || {}).filter(([key]) => !['fileName', 'type'].includes(key));
                                const availableParams = Object.keys(parameterTypes).filter(key => !(jobInfo.params && jobInfo.params[key]));
                                
                                return `
                                    <div class="node-card">
                                        <div class="node-header">
                                            <div class="node-title">
                                                <input type="checkbox" class="node-checkbox" data-job="${job}" onchange="toggleJobSelection('${job}', this.checked)" ${selectedJobs.has(job) ? 'checked' : ''}>
                                                ${job}
                                                <span style="font-weight: normal; color: #6c757d; font-size: 12px;">(${jobInfo.type})</span>
                                            </div>
                                            <div class="node-actions">
                                                <span class="node-status ${jobInfo.status ? 'status-' + jobInfo.status : 'status-default'}">
                                                    ${jobInfo.status ? jobInfo.status.toUpperCase() : 'STATUS'}
                                                </span>
                                                <button class="btn btn-secondary btn-xs" onclick="duplicateJob('${job}')">
                                                    Duplicate
                                                </button>
                                                <button class="btn btn-danger btn-xs" onclick="removeJob('${job}')">
                                                    Remove
                                                </button>
                                            </div>
                                        </div>
                                        
                                        <div class="node-params">
                                            ${customParams.map(([key, value]) => `
                                                <div class="param-item">
                                                    <span class="param-label">${parameterTypes[key]?.label || key}:</span>
                                                    <select class="config-select" onchange="updateJobParam('${job}', '${key}', this.value)">
                                                        ${parameterTypes[key].values.map(opt => 
                                                            `<option value="${opt}" ${opt === value ? 'selected' : ''}>${opt}</option>`
                                                        ).join('')}
                                                    </select>
                                                    <button class="remove-param-btn" onclick="removeJobParam('${job}', '${key}')">×</button>
                                                </div>
                                            `).join('')}
                                            
                                            ${availableParams.length > 0 ? `
                                            <div class="add-param-section">
                                                <select class="param-type-select" id="param-select-${job}">
                                                    <option value="">Add Parameter</option>
                                                    ${availableParams.map(key => 
                                                        `<option value="${key}">${parameterTypes[key].label}</option>`
                                                    ).join('')}
                                                </select>
                                                <button class="add-param-btn" onclick="addJobParam('${job}')">Add</button>
                                            </div>
                                            ` : ''}
                                        </div>
                                    </div>
                                `;
                            }).join('')}
                        </div>
                    </div>
                `;
            }).join('');
        }

        // 获取完整的上下游关系，包括复制的作业
        function getFullLineageWithDuplicates(jobName) {
            if (!jobsData[jobName]) return { upstream: [], downstream: [] };
            
            const job = jobsData[jobName];
            const upstream = [...job.upstream];
            const downstream = [...job.downstream];
            
            // 递归获取上游的上游
            function getAllUpstream(nodeName, visited = new Set()) {
                if (visited.has(nodeName)) return;
                visited.add(nodeName);
                
                const currentNode = jobsData[nodeName];
                if (!currentNode) return;
                
                currentNode.upstream.forEach(upNode => {
                    if (!upstream.includes(upNode)) {
                        upstream.push(upNode);
                    }
                    getAllUpstream(upNode, visited);
                });
            }
            
            // 递归获取下游的下游
            function getAllDownstream(nodeName, visited = new Set()) {
                if (visited.has(nodeName)) return;
                visited.add(nodeName);
                
                const currentNode = jobsData[nodeName];
                if (!currentNode) return;
                
                currentNode.downstream.forEach(downNode => {
                    if (!downstream.includes(downNode)) {
                        downstream.push(downNode);
                    }
                    getAllDownstream(downNode, visited);
                });
            }
            
            getAllUpstream(jobName);
            getAllDownstream(jobName);
            
            // 添加复制的作业
            if (duplicatedJobs[jobName]) {
                duplicatedJobs[jobName].forEach(copiedJob => {
                    if (!upstream.includes(copiedJob) && !downstream.includes(copiedJob)) {
                        upstream.push(copiedJob);
                    }
                });
            }
            
            return {
                upstream: [...new Set(upstream)].sort(),
                downstream: [...new Set(downstream)].sort()
            };
        }

        // 切换作业选择
        function toggleJobSelection(jobName, checked) {
            if (checked) {
                selectedJobs.add(jobName);
            } else {
                selectedJobs.delete(jobName);
            }
        }

        // 切换批次选择
        function toggleBatchSelection(batchIndex, checked) {
            const batchContainer = document.getElementById('batchContainer');
            const batch = batchContainer.children[batchIndex];
            const checkboxes = batch.querySelectorAll('.node-checkbox');
            
            checkboxes.forEach(checkbox => {
                const jobName = checkbox.dataset.job;
                checkbox.checked = checked;
                toggleJobSelection(jobName, checked);
            });
        }

        // 复制作业
        function duplicateJob(jobName) {
            const jobInfo = jobsData[jobName];
            
            // 生成唯一的新作业名
            let counter = 1;
            let newJobName;
            do {
                newJobName = `${jobName}_copy${counter}`;
                counter++;
            } while (jobsData[newJobName]);
            
            // 创建副本
            jobsData[newJobName] = {
                ...jobInfo,
                params: jobInfo.params ? {...jobInfo.params} : undefined,
                status: undefined // 重置状态
            };
            
            // 记录复制关系
            if (!duplicatedJobs[currentSelectedJob]) {
                duplicatedJobs[currentSelectedJob] = [];
            }
            duplicatedJobs[currentSelectedJob].push(newJobName);
            
            // 立即重新渲染
            renderBatchView(currentSelectedJob);
        }

        // 移除作业
        function removeJob(jobName) {
            if (confirm(`Are you sure you want to remove job "${jobName}"?`)) {
                delete jobsData[jobName];
                selectedJobs.delete(jobName);
                
                // 从复制关系中移除
                for (let key in duplicatedJobs) {
                    duplicatedJobs[key] = duplicatedJobs[key].filter(job => job !== jobName);
                }
                
                renderBatchView(currentSelectedJob);
            }
        }

        // 添加作业参数
        function addJobParam(jobName) {
            const selectElement = document.getElementById(`param-select-${jobName}`);
            const paramType = selectElement.value;
            
            if (paramType && parameterTypes[paramType]) {
                if (!jobsData[jobName].params) {
                    jobsData[jobName].params = {};
                }
                jobsData[jobName].params[paramType] = parameterTypes[paramType].values[0];
                renderBatchView(currentSelectedJob);
            }
        }

        // 移除作业参数
        function removeJobParam(jobName, paramKey) {
            if (jobsData[jobName].params) {
                delete jobsData[jobName].params[paramKey];
                renderBatchView(currentSelectedJob);
            }
        }

        // 更新作业参数
        function updateJobParam(jobName, paramKey, value) {
            if (jobsData[jobName].params) {
                jobsData[jobName].params[paramKey] = value;
            }
        }

        // 运行选中的作业
        function runSelectedJobs() {
            if (selectedJobs.size === 0) {
                alert('Please select at least one job to run');
                return;
            }

            // 按批次分组（基于作业类型）
            const batches = {};
            selectedJobs.forEach(jobName => {
                const type = jobsData[jobName]?.type;
                if (type) {
                    if (!batches[type]) batches[type] = [];
                    batches[type].push(jobName);
                }
            });

            // 设置状态为运行中
            selectedJobs.forEach(jobName => {
                jobsData[jobName].status = 'running';
            });
            renderBatchView(currentSelectedJob);

            // 按批次顺序执行
            const batchTypes = Object.keys(batches);
            let currentBatchIndex = 0;

            function executeNextBatch() {
                if (currentBatchIndex >= batchTypes.length) {
                    alert('All batches completed execution');
                    return;
                }

                const batchType = batchTypes[currentBatchIndex];
                const batchJobs = batches[batchType];
                
                // 并行执行当前批次
                let completed = 0;
                batchJobs.forEach(jobName => {
                    setTimeout(() => {
                        jobsData[jobName].status = Math.random() > 0.2 ? 'success' : 'failed';
                        renderBatchView(currentSelectedJob);
                        
                        completed++;
                        if (completed === batchJobs.length) {
                            currentBatchIndex++;
                            executeNextBatch();
                        }
                    }, 1000 + Math.random() * 2000);
                });
            }

            executeNextBatch();
        }

        // 初始化页面
        document.addEventListener('DOMContentLoaded', initializePage);
    </script>
</body>
</html>
