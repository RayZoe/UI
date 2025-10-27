<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Workflow Orchestrator - Big Data Platform</title>
    <style>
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

        .lineage-panel {
            width: 400px;
            background: #f8f9fa;
            border-right: 1px solid #e9ecef;
            padding: 20px;
            overflow-y: auto;
        }

        .search-section {
            margin-bottom: 20px;
            position: relative;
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

        .search-btn {
            padding: 10px 16px;
            background: #3498db;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
        }

        .suggestions-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            right: 0;
            background: white;
            border: 1px solid #ddd;
            border-radius: 6px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            max-height: 200px;
            overflow-y: auto;
            z-index: 100;
            display: none;
        }

        .suggestion-item {
            padding: 10px 12px;
            cursor: pointer;
            border-bottom: 1px solid #f0f0f0;
            font-size: 14px;
        }

        .suggestion-item:hover {
            background: #f0f8ff;
        }

        .suggestion-item:last-child {
            border-bottom: none;
        }

        .suggestion-type {
            font-size: 11px;
            padding: 1px 4px;
            border-radius: 2px;
            background: #ecf0f1;
            color: #6c757d;
            margin-left: 6px;
        }

        .add-step-btn {
            width: 100%;
            padding: 12px;
            background: #27ae60;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 500;
            margin-bottom: 16px;
            transition: background 0.3s ease;
            font-size: 14px;
        }

        .add-step-btn:hover {
            background: #219a52;
        }

        .add-step-btn:disabled {
            background: #bdc3c7;
            cursor: not-allowed;
        }

        .lineage-visualization {
            background: white;
            border-radius: 8px;
            padding: 16px;
            border: 1px solid #e9ecef;
        }

        .lineage-title {
            font-weight: 600;
            margin-bottom: 12px;
            color: #2c3e50;
            font-size: 14px;
        }

        .lineage-flow {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .lineage-level {
            display: flex;
            align-items: center;
            gap: 8px;
            min-height: 40px;
        }

        .level-label {
            font-size: 12px;
            color: #6c757d;
            min-width: 80px;
            text-align: right;
        }

        .level-nodes {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .lineage-node {
            padding: 6px 10px;
            background: white;
            border: 1px solid #e9ecef;
            border-radius: 4px;
            font-size: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .lineage-node:hover {
            border-color: #3498db;
            background: #f0f8ff;
        }

        .lineage-node.selected {
            border-color: #27ae60;
            background: #f0fff4;
            font-weight: 600;
        }

        .lineage-node.target {
            border-color: #e74c3c;
            background: #fff0f0;
            font-weight: 600;
        }

        .node-type {
            font-size: 10px;
            padding: 1px 4px;
            border-radius: 2px;
            background: #ecf0f1;
            color: #6c757d;
            margin-left: 4px;
        }

        .flow-arrow {
            text-align: center;
            color: #6c757d;
            font-size: 12px;
            margin: 4px 0;
        }

        .canvas-panel {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
            background: #f8f9fa;
        }

        .steps-container {
            display: flex;
            flex-direction: column;
            gap: 16px;
            max-width: 900px;
            margin: 0 auto;
        }

        .step-card {
            background: white;
            border-radius: 8px;
            padding: 16px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            border-left: 4px solid #3498db;
        }

        .step-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            padding-bottom: 10px;
            border-bottom: 1px solid #e9ecef;
        }

        .step-title {
            font-size: 16px;
            font-weight: 600;
            color: #2c3e50;
        }

        .step-actions {
            display: flex;
            gap: 6px;
        }

        .nodes-container {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-bottom: 12px;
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
        }

        .node-actions {
            display: flex;
            gap: 6px;
            align-items: center;
        }

        .node-status {
            font-size: 11px;
            padding: 2px 6px;
            border-radius: 4px;
            font-weight: 500;
        }

        .status-pending { 
            background: #fff3cd; 
            color: #856404; 
        }
        .status-running { 
            background: #cce7ff; 
            color: #004085; 
        }
        .status-success { 
            background: #d4edda; 
            color: #155724; 
        }
        .status-failed { 
            background: #f8d7da; 
            color: #721c24; 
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

        .add-node-btn {
            background: #f8f9fa;
            border: 1px dashed #dee2e6;
            padding: 8px;
            border-radius: 6px;
            cursor: pointer;
            text-align: center;
            color: #6c757d;
            transition: all 0.3s ease;
            font-size: 12px;
        }

        .add-node-btn:hover {
            border-color: #3498db;
            color: #3498db;
            background: #f0f8ff;
        }

        .execution-results {
            margin-top: 12px;
            padding: 10px;
            background: #f8f9fa;
            border-radius: 6px;
            border-left: 4px solid #3498db;
            display: none;
        }

        .results-title {
            font-weight: 600;
            margin-bottom: 6px;
            color: #2c3e50;
            font-size: 13px;
        }

        .result-item {
            padding: 4px 6px;
            margin-bottom: 3px;
            background: white;
            border-radius: 4px;
            font-family: 'Monaco', 'Menlo', monospace;
            font-size: 10px;
            border-left: 3px solid #27ae60;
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

        .hidden {
            display: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <div id="bundleEditorView" class="editor-container">
            <div class="editor-header">
                <h2 id="editorTitle">Workflow Orchestrator</h2>
                <div class="action-buttons">
                    <button class="btn btn-primary" onclick="runBundle()">
                        Run All
                    </button>
                </div>
            </div>

            <div class="editor-content">
                <div class="lineage-panel">
                    <div class="search-section">
                        <div class="search-box">
                            <input type="text" class="search-input" id="searchInput" 
                                   placeholder="Search for nodes (e.g., report1, xxxx1_1.py)">
                            <button class="search-btn" onclick="searchLineage()">Search</button>
                        </div>
                        <div class="suggestions-dropdown" id="suggestionsDropdown"></div>
                        <button class="add-step-btn" id="addStepBtn" disabled onclick="addStepFromSelection()">
                            Add Step
                        </button>
                    </div>

                    <div id="lineageResults">
                        <div class="empty-state">
                            <h3>Search for Nodes</h3>
                            <p>Enter a node name to discover lineage relationships</p>
                        </div>
                    </div>
                </div>

                <div class="canvas-panel">
                    <div id="stepsContainer" class="steps-container">
                        <div class="empty-state">
                            <h3>No Steps Added Yet</h3>
                            <p>Search for nodes in the lineage panel and add them as steps</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // 扩展的血缘数据 - 添加了更多示例
        const lineageData = {
            "report1": {
                type: "tableau",
                upstream: ["xxxx1_1.py", "xxxx1_2.py", "xxxx_spark_job_1_1", "xxxx_spark_job_1_2"],
                downstream: [],
                description: "Daily sales dashboard"
            },
            "xxxx1_1.py": {
                type: "python",
                upstream: ["raw_data_extract_1", "data_validation_1"],
                downstream: ["report1"],
                description: "Data transformation script 1.1"
            },
            "xxxx1_2.py": {
                type: "python", 
                upstream: ["raw_data_extract_2", "data_validation_2"],
                downstream: ["report1"],
                description: "Data transformation script 1.2"
            },
            "xxxx_spark_job_1_1": {
                type: "spark",
                upstream: ["hive_table_1", "hdfs_data_1"],
                downstream: ["report1"],
                description: "Spark processing job 1.1"
            },
            "xxxx_spark_job_1_2": {
                type: "spark",
                upstream: ["hive_table_2", "hdfs_data_2"],
                downstream: ["report1"],
                description: "Spark processing job 1.2"
            },
            "raw_data_extract_1": {
                type: "sql",
                upstream: ["source_db_table_1"],
                downstream: ["xxxx1_1.py"],
                description: "Raw data extraction from source 1"
            },
            "raw_data_extract_2": {
                type: "sql",
                upstream: ["source_db_table_2"],
                downstream: ["xxxx1_2.py"],
                description: "Raw data extraction from source 2"
            },
            "data_validation_1": {
                type: "python",
                upstream: ["raw_data_extract_1"],
                downstream: ["xxxx1_1.py"],
                description: "Data validation script 1"
            },
            "data_validation_2": {
                type: "python",
                upstream: ["raw_data_extract_2"],
                downstream: ["xxxx1_2.py"],
                description: "Data validation script 2"
            },
            "hive_table_1": {
                type: "hive",
                upstream: ["hdfs_data_1"],
                downstream: ["xxxx_spark_job_1_1"],
                description: "Hive table for analytics 1"
            },
            "hive_table_2": {
                type: "hive",
                upstream: ["hdfs_data_2"],
                downstream: ["xxxx_spark_job_1_2"],
                description: "Hive table for analytics 2"
            },
            "hdfs_data_1": {
                type: "hdfs",
                upstream: [],
                downstream: ["hive_table_1", "xxxx_spark_job_1_1"],
                description: "HDFS raw data storage 1"
            },
            "hdfs_data_2": {
                type: "hdfs",
                upstream: [],
                downstream: ["hive_table_2", "xxxx_spark_job_1_2"],
                description: "HDFS raw data storage 2"
            },
            "source_db_table_1": {
                type: "database",
                upstream: [],
                downstream: ["raw_data_extract_1"],
                description: "Source database table 1"
            },
            "source_db_table_2": {
                type: "database",
                upstream: [],
                downstream: ["raw_data_extract_2"],
                description: "Source database table 2"
            },
            "report2": {
                type: "tableau",
                upstream: ["xxxx2_1.py", "xxxx2_2.py", "xxxx_spark_job_2_1"],
                downstream: [],
                description: "Customer analytics dashboard"
            },
            "xxxx2_1.py": {
                type: "python",
                upstream: ["customer_data_extract", "data_cleaning_2"],
                downstream: ["report2"],
                description: "Customer analytics script 2.1"
            },
            "xxxx2_2.py": {
                type: "python",
                upstream: ["behavior_data_extract", "data_cleaning_3"],
                downstream: ["report2"],
                description: "Behavior analytics script 2.2"
            },
            "xxxx_spark_job_2_1": {
                type: "spark",
                upstream: ["customer_hive_table", "behavior_hive_table"],
                downstream: ["report2"],
                description: "Spark customer analytics job"
            },
            "customer_data_extract": {
                type: "sql",
                upstream: ["customer_source_table"],
                downstream: ["xxxx2_1.py"],
                description: "Customer data extraction"
            },
            "behavior_data_extract": {
                type: "sql",
                upstream: ["behavior_source_table"],
                downstream: ["xxxx2_2.py"],
                description: "Behavior data extraction"
            },
            "data_cleaning_2": {
                type: "python",
                upstream: ["customer_data_extract"],
                downstream: ["xxxx2_1.py"],
                description: "Customer data cleaning"
            },
            "data_cleaning_3": {
                type: "python",
                upstream: ["behavior_data_extract"],
                downstream: ["xxxx2_2.py"],
                description: "Behavior data cleaning"
            },
            "customer_hive_table": {
                type: "hive",
                upstream: ["customer_hdfs_data"],
                downstream: ["xxxx_spark_job_2_1"],
                description: "Customer data hive table"
            },
            "behavior_hive_table": {
                type: "hive",
                upstream: ["behavior_hdfs_data"],
                downstream: ["xxxx_spark_job_2_1"],
                description: "Behavior data hive table"
            },
            "customer_hdfs_data": {
                type: "hdfs",
                upstream: [],
                downstream: ["customer_hive_table"],
                description: "Customer HDFS data"
            },
            "behavior_hdfs_data": {
                type: "hdfs",
                upstream: [],
                downstream: ["behavior_hive_table"],
                description: "Behavior HDFS data"
            },
            "customer_source_table": {
                type: "database",
                upstream: [],
                downstream: ["customer_data_extract"],
                description: "Customer source table"
            },
            "behavior_source_table": {
                type: "database",
                upstream: [],
                downstream: ["behavior_data_extract"],
                description: "Behavior source table"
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

        let currentBundle = {
            id: 'bundle_' + Date.now(),
            name: "Workflow Bundle",
            steps: [],
            selectedNode: null
        };

        function updateEditorTitle() {
            document.getElementById('editorTitle').textContent = currentBundle.name;
        }

        // 模糊搜索函数
        function fuzzySearch(query, data) {
            if (!query) return [];
            
            const results = [];
            const lowercaseQuery = query.toLowerCase();
            
            for (const [key, value] of Object.entries(data)) {
                // 检查节点名称是否匹配
                if (key.toLowerCase().includes(lowercaseQuery)) {
                    results.push({
                        name: key,
                        type: value.type,
                        description: value.description
                    });
                }
            }
            
            return results;
        }

        // 显示搜索建议
        function showSuggestions(query) {
            const dropdown = document.getElementById('suggestionsDropdown');
            
            if (!query) {
                dropdown.style.display = 'none';
                return;
            }
            
            const suggestions = fuzzySearch(query, lineageData);
            
            if (suggestions.length === 0) {
                dropdown.style.display = 'none';
                return;
            }
            
            dropdown.innerHTML = suggestions.map(suggestion => `
                <div class="suggestion-item" onclick="selectSuggestion('${suggestion.name}')">
                    ${suggestion.name}
                    <span class="suggestion-type">${suggestion.type}</span>
                    <div style="font-size: 11px; color: #6c757d; margin-top: 2px;">${suggestion.description}</div>
                </div>
            `).join('');
            
            dropdown.style.display = 'block';
        }

        // 选择建议项
        function selectSuggestion(nodeName) {
            document.getElementById('searchInput').value = nodeName;
            document.getElementById('suggestionsDropdown').style.display = 'none';
            searchLineage();
        }

        // 获取节点的完整上下游关系
        function getFullLineage(nodeName) {
            if (!lineageData[nodeName]) return null;
            
            const node = lineageData[nodeName];
            const upstream = [...node.upstream];
            const downstream = [...node.downstream];
            
            // 递归获取上游的上游
            function getAllUpstream(nodeName, visited = new Set()) {
                if (visited.has(nodeName)) return;
                visited.add(nodeName);
                
                const currentNode = lineageData[nodeName];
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
                
                const currentNode = lineageData[nodeName];
                if (!currentNode) return;
                
                currentNode.downstream.forEach(downNode => {
                    if (!downstream.includes(downNode)) {
                        downstream.push(downNode);
                    }
                    getAllDownstream(downNode, visited);
                });
            }
            
            getAllUpstream(nodeName);
            getAllDownstream(nodeName);
            
            return {
                node: nodeName,
                type: node.type,
                description: node.description,
                upstream: [...new Set(upstream)].sort(),
                downstream: [...new Set(downstream)].sort()
            };
        }

        function searchLineage() {
            const searchTerm = document.getElementById('searchInput').value.trim();
            const resultsContainer = document.getElementById('lineageResults');
            const addStepBtn = document.getElementById('addStepBtn');

            if (!searchTerm) {
                alert('Please enter a node name to search');
                return;
            }

            const fullLineage = getFullLineage(searchTerm);
            
            if (fullLineage) {
                resultsContainer.innerHTML = `
                    <div class="lineage-visualization">
                        <div class="lineage-title">Lineage for: ${searchTerm} <span class="node-type">${fullLineage.type}</span></div>
                        <div class="lineage-flow">
                            ${fullLineage.upstream.length > 0 ? `
                                <div class="lineage-level">
                                    <div class="level-label">Upstream</div>
                                    <div class="level-nodes">
                                        ${fullLineage.upstream.map(upNode => `
                                            <div class="lineage-node" onclick="selectNode('${upNode}')">
                                                ${upNode}
                                                <span class="node-type">${lineageData[upNode]?.type}</span>
                                            </div>
                                        `).join('')}
                                    </div>
                                </div>
                                <div class="flow-arrow">↓</div>
                            ` : ''}
                            
                            <div class="lineage-level">
                                <div class="level-label">Target</div>
                                <div class="level-nodes">
                                    <div class="lineage-node target" onclick="selectNode('${searchTerm}')">
                                        ${searchTerm}
                                        <span class="node-type">${fullLineage.type}</span>
                                    </div>
                                </div>
                            </div>
                            
                            ${fullLineage.downstream.length > 0 ? `
                                <div class="flow-arrow">↓</div>
                                <div class="lineage-level">
                                    <div class="level-label">Downstream</div>
                                    <div class="level-nodes">
                                        ${fullLineage.downstream.map(downNode => `
                                            <div class="lineage-node" onclick="selectNode('${downNode}')">
                                                ${downNode}
                                                <span class="node-type">${lineageData[downNode]?.type}</span>
                                            </div>
                                        `).join('')}
                                    </div>
                                </div>
                            ` : ''}
                        </div>
                    </div>
                `;

                addStepBtn.disabled = false;
                currentBundle.selectedNode = searchTerm;
            } else {
                resultsContainer.innerHTML = `
                    <div class="empty-state">
                        <h3>Node Not Found</h3>
                        <p>No lineage data found for "${searchTerm}"</p>
                    </div>
                `;
                addStepBtn.disabled = true;
            }
        }

        function selectNode(nodeName) {
            document.querySelectorAll('.lineage-node').forEach(node => {
                node.classList.remove('selected');
            });
            event.target.closest('.lineage-node').classList.add('selected');
            currentBundle.selectedNode = nodeName;
            document.getElementById('addStepBtn').disabled = false;
        }

        function addStepFromSelection() {
            if (!currentBundle.selectedNode) return;
            
            const nodeInfo = lineageData[currentBundle.selectedNode];
            const newStep = {
                id: 'step_' + Date.now(),
                nodes: [{
                    id: 'node_' + Date.now(),
                    nodeName: currentBundle.selectedNode,
                    nodeType: nodeInfo.type,
                    params: {
                        fileName: currentBundle.selectedNode,
                        type: nodeInfo.type
                    },
                    status: 'pending'
                }]
            };

            currentBundle.steps.push(newStep);
            updateEditorTitle();
            renderSteps();
            
            currentBundle.selectedNode = null;
            document.getElementById('addStepBtn').disabled = true;
            document.querySelectorAll('.lineage-node').forEach(node => {
                node.classList.remove('selected');
            });
        }

        function addNodeToStep(stepIndex) {
            if (!currentBundle.selectedNode) {
                alert('Please select a node from lineage first');
                return;
            }
            
            const nodeInfo = lineageData[currentBundle.selectedNode];
            const newNode = {
                id: 'node_' + Date.now(),
                nodeName: currentBundle.selectedNode,
                nodeType: nodeInfo.type,
                params: {
                    fileName: currentBundle.selectedNode,
                    type: nodeInfo.type
                },
                status: 'pending'
            };
            
            currentBundle.steps[stepIndex].nodes.push(newNode);
            renderSteps();
            
            currentBundle.selectedNode = null;
            document.getElementById('addStepBtn').disabled = true;
        }

        function addParameter(stepIndex, nodeIndex) {
            const selectElement = document.querySelector(`[data-step="${stepIndex}"][data-node="${nodeIndex}"] .param-type-select`);
            const paramType = selectElement.value;
            
            if (paramType && parameterTypes[paramType]) {
                currentBundle.steps[stepIndex].nodes[nodeIndex].params[paramType] = parameterTypes[paramType].values[0];
                renderSteps();
            }
        }

        function removeParameter(stepIndex, nodeIndex, paramKey) {
            delete currentBundle.steps[stepIndex].nodes[nodeIndex].params[paramKey];
            renderSteps();
        }

        function updateNodeParam(stepIndex, nodeIndex, paramKey, value) {
            currentBundle.steps[stepIndex].nodes[nodeIndex].params[paramKey] = value;
        }

        function duplicateNode(stepIndex, nodeIndex) {
            const original = currentBundle.steps[stepIndex].nodes[nodeIndex];
            const duplicate = JSON.parse(JSON.stringify(original));
            duplicate.id = 'node_' + Date.now();
            duplicate.nodeName = original.nodeName;
            currentBundle.steps[stepIndex].nodes.splice(nodeIndex + 1, 0, duplicate);
            renderSteps();
        }

        function removeNode(stepIndex, nodeIndex) {
            if (currentBundle.steps[stepIndex].nodes.length > 1) {
                currentBundle.steps[stepIndex].nodes.splice(nodeIndex, 1);
                renderSteps();
            } else {
                alert('Cannot remove the only node in a step');
            }
        }

        function removeStep(stepIndex) {
            currentBundle.steps.splice(stepIndex, 1);
            updateEditorTitle();
            renderSteps();
        }

        function runNode(stepIndex, nodeIndex) {
            const node = currentBundle.steps[stepIndex].nodes[nodeIndex];
            
            // 更新状态为运行中
            node.status = 'running';
            renderSteps();
            
            // 模拟执行过程
            setTimeout(() => {
                // 随机成功或失败
                node.status = Math.random() > 0.2 ? 'success' : 'failed';
                renderSteps();
                
                // 显示执行结果
                alert(`Node "${node.nodeName}" execution ${node.status === 'success' ? 'succeeded' : 'failed'}`);
            }, 1500);
        }

        function runStep(stepIndex) {
            const step = currentBundle.steps[stepIndex];
            
            // 更新所有节点状态为运行中
            step.nodes.forEach(node => {
                node.status = 'running';
            });
            renderSteps();
            
            // 模拟执行过程
            let completedNodes = 0;
            
            step.nodes.forEach((node, nodeIndex) => {
                setTimeout(() => {
                    // 随机成功或失败
                    node.status = Math.random() > 0.2 ? 'success' : 'failed';
                    renderSteps();
                    
                    completedNodes++;
                    
                    // 当所有节点执行完成时显示结果
                    if (completedNodes === step.nodes.length) {
                        const allSuccess = step.nodes.every(n => n.status === 'success');
                        alert(`Step ${stepIndex + 1} execution ${allSuccess ? 'succeeded' : 'completed with some failures'}`);
                    }
                }, 1000 + (nodeIndex * 500));
            });
        }

        function runBundle() {
            if (currentBundle.steps.length === 0) {
                alert('Please add at least one step to run');
                return;
            }

            if (!confirm(`Run workflow "${currentBundle.name}"?`)) return;

            // 重置所有节点状态
            currentBundle.steps.forEach(step => {
                step.nodes.forEach(node => {
                    node.status = 'running';
                });
            });
            renderSteps();

            // 模拟执行过程
            let completedSteps = 0;
            
            currentBundle.steps.forEach((step, stepIndex) => {
                setTimeout(() => {
                    // 执行当前step的所有节点
                    let completedNodes = 0;
                    
                    step.nodes.forEach((node, nodeIndex) => {
                        setTimeout(() => {
                            // 随机成功或失败
                            node.status = Math.random() > 0.2 ? 'success' : 'failed';
                            renderSteps();
                            
                            completedNodes++;
                            
                            // 当step的所有节点执行完成时
                            if (completedNodes === step.nodes.length) {
                                completedSteps++;
                                
                                // 当所有step执行完成时显示结果
                                if (completedSteps === currentBundle.steps.length) {
                                    const allSuccess = currentBundle.steps.every(s => 
                                        s.nodes.every(n => n.status === 'success')
                                    );
                                    
                                    if (allSuccess) {
                                        alert('✅ Workflow completed successfully!');
                                    } else {
                                        alert('⚠️ Workflow completed with some failures');
                                    }
                                }
                            }
                        }, 500 + (nodeIndex * 300));
                    });
                }, stepIndex * 2000);
            });
        }

        function renderSteps() {
            const container = document.getElementById('stepsContainer');
            
            if (currentBundle.steps.length === 0) {
                container.innerHTML = '<div class="empty-state"><h3>No Steps Added</h3><p>Add steps from the lineage panel</p></div>';
                return;
            }

            container.innerHTML = currentBundle.steps.map((step, stepIndex) => {
                return `
                <div class="step-card">
                    <div class="step-header">
                        <div class="step-title">Step ${stepIndex + 1}</div>
                        <div class="step-actions">
                            <button class="btn btn-success btn-sm" onclick="runStep(${stepIndex})">
                                Run All
                            </button>
                            <button class="btn btn-danger btn-sm" onclick="removeStep(${stepIndex})">
                                Remove Step
                            </button>
                        </div>
                    </div>
                    
                    <div class="nodes-container">
                        ${step.nodes.map((node, nodeIndex) => {
                            const customParams = Object.entries(node.params).filter(([key]) => !['fileName', 'type'].includes(key));
                            const availableParams = Object.keys(parameterTypes).filter(key => !node.params[key]);
                            
                            return `
                                <div class="node-card" data-step="${stepIndex}" data-node="${nodeIndex}">
                                    <div class="node-header">
                                        <div class="node-title">${node.nodeName} <span style="font-weight: normal; color: #6c757d; font-size: 12px;">(${node.params.type})</span></div>
                                        <div class="node-actions">
                                            <span class="node-status status-${node.status}">${node.status.toUpperCase()}</span>
                                            <button class="btn btn-primary btn-xs" onclick="runNode(${stepIndex}, ${nodeIndex})">
                                                Run
                                            </button>
                                            <button class="btn btn-secondary btn-xs" onclick="duplicateNode(${stepIndex}, ${nodeIndex})">
                                                Duplicate
                                            </button>
                                            <button class="btn btn-danger btn-xs" onclick="removeNode(${stepIndex}, ${nodeIndex})">
                                                Remove
                                            </button>
                                        </div>
                                    </div>
                                    
                                    <div class="node-params">
                                        ${customParams.map(([key, value]) => `
                                            <div class="param-item">
                                                <span class="param-label">${parameterTypes[key]?.label || key}:</span>
                                                <select class="config-select" onchange="updateNodeParam(${stepIndex}, ${nodeIndex}, '${key}', this.value)">
                                                    ${parameterTypes[key].values.map(opt => 
                                                        `<option value="${opt}" ${opt === value ? 'selected' : ''}>${opt}</option>`
                                                    ).join('')}
                                                </select>
                                                <button class="remove-param-btn" onclick="removeParameter(${stepIndex}, ${nodeIndex}, '${key}')">×</button>
                                            </div>
                                        `).join('')}
                                        
                                        ${availableParams.length > 0 ? `
                                        <div class="add-param-section">
                                            <select class="param-type-select">
                                                <option value="">Add Parameter</option>
                                                ${availableParams.map(key => 
                                                    `<option value="${key}">${parameterTypes[key].label}</option>`
                                                ).join('')}
                                            </select>
                                            <button class="add-param-btn" onclick="addParameter(${stepIndex}, ${nodeIndex})">Add</button>
                                        </div>
                                        ` : ''}
                                    </div>
                                </div>
                            `;
                        }).join('')}
                        
                        <div class="add-node-btn" onclick="addNodeToStep(${stepIndex})">
                            + Add Node to this Step
                        </div>
                    </div>
                </div>
                `;
            }).join('');
        }

        document.addEventListener('DOMContentLoaded', function() {
            updateEditorTitle();
            
            // 搜索框事件监听
            const searchInput = document.getElementById('searchInput');
            searchInput.addEventListener('keypress', function(e) {
                if (e.key === 'Enter') searchLineage();
            });
            
            // 输入时显示搜索建议
            searchInput.addEventListener('input', function() {
                showSuggestions(this.value);
            });
            
            // 点击页面其他地方时隐藏建议
            document.addEventListener('click', function(e) {
                if (!e.target.closest('.search-section')) {
                    document.getElementById('suggestionsDropdown').style.display = 'none';
                }
            });
        });
    </script>
</body>
</html>
