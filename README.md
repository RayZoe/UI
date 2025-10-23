我将为您创建一个完整的可执行HTML文件，包含所有UI功能。以下是完整的代码：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Workflow Orchestrator - Big Data Management Platform</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Arial, sans-serif;
        }
        
        body {
            background: #f5f7fa;
            color: #333;
        }
        
        .container {
            padding: 20px;
            min-height: 100vh;
        }
        
        .bundle-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding: 20px;
            background: white;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            border-left: 4px solid #1890ff;
        }
        
        .action-buttons {
            display: flex;
            gap: 10px;
        }
        
        .action-buttons button {
            padding: 10px 20px;
            border: 1px solid #d9d9d9;
            background: white;
            cursor: pointer;
            border-radius: 6px;
            font-weight: 500;
            transition: all 0.3s ease;
        }
        
        .action-buttons button:hover {
            border-color: #1890ff;
            color: #1890ff;
        }
        
        .action-buttons button.primary {
            background: #1890ff;
            color: white;
            border-color: #1890ff;
        }
        
        .action-buttons button.primary:hover {
            background: #40a9ff;
            border-color: #40a9ff;
        }

        /* Search Bar */
        .search-container {
            margin-bottom: 20px;
            padding: 20px;
            background: white;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        
        .search-box {
            display: flex;
            gap: 12px;
            align-items: center;
        }
        
        .search-input {
            flex: 1;
            padding: 12px 16px;
            border: 1px solid #d9d9d9;
            border-radius: 8px;
            font-size: 14px;
            transition: border-color 0.3s;
        }
        
        .search-input:focus {
            outline: none;
            border-color: #1890ff;
            box-shadow: 0 0 0 2px rgba(24, 144, 255, 0.2);
        }
        
        .search-btn {
            padding: 12px 24px;
            background: #1890ff;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 500;
            transition: background 0.3s;
        }
        
        .search-btn:hover {
            background: #40a9ff;
        }
        
        /* Lineage Results */
        .lineage-results {
            margin-top: 20px;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 8px;
            border-left: 4px solid #52c41a;
            display: none;
        }
        
        .lineage-title {
            font-weight: 600;
            margin-bottom: 16px;
            color: #333;
            font-size: 16px;
        }
        
        .lineage-path {
            margin-bottom: 16px;
            padding: 16px;
            background: white;
            border-radius: 8px;
            border: 1px solid #e8e8e8;
        }
        
        .upstream-item {
            padding: 8px 16px;
            margin: 4px;
            background: #e6f7ff;
            border-radius: 6px;
            display: inline-block;
            font-size: 13px;
            border: 1px solid #91d5ff;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 500;
        }
        
        .upstream-item:hover {
            background: #bae7ff;
            transform: translateY(-1px);
        }
        
        .upstream-item.selected {
            background: #b7eb8f;
            border-color: #73d13d;
            color: #389e0d;
        }
        
        .run-selected-btn {
            background: #52c41a;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 500;
            margin-top: 16px;
            transition: background 0.3s;
        }
        
        .run-selected-btn:hover {
            background: #73d13d;
        }
        
        /* Step Styles */
        .step {
            margin: 24px 0;
            border: 2px solid #e8e8e8;
            border-radius: 12px;
            padding: 24px;
            background: white;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            cursor: move;
            transition: all 0.3s ease;
            position: relative;
        }
        
        .step::before {
            content: '';
            position: absolute;
            left: -12px;
            top: 50%;
            transform: translateY(-50%);
            width: 8px;
            height: 8px;
            background: #1890ff;
            border-radius: 50%;
        }
        
        .step.dragging {
            opacity: 0.8;
            transform: scale(1.02);
            box-shadow: 0 8px 24px rgba(0,0,0,0.15);
            border-color: #1890ff;
        }
        
        .step-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 24px;
            padding-bottom: 16px;
            border-bottom: 2px solid #f0f0f0;
        }
        
        .step-title-input {
            border: 1px solid #d9d9d9;
            padding: 12px 16px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            width: 300px;
            transition: border-color 0.3s;
        }
        
        .step-title-input:focus {
            outline: none;
            border-color: #1890ff;
            box-shadow: 0 0 0 2px rgba(24, 144, 255, 0.2);
        }
        
        .step-order {
            background: linear-gradient(135deg, #1890ff, #096dd9);
            color: white;
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: 600;
        }
        
        /* Node Styles */
        .nodes-container {
            display: flex;
            flex-direction: column;
            gap: 16px;
            margin-bottom: 20px;
        }
        
        .node {
            border: 1px solid #e8e8e8;
            border-radius: 8px;
            padding: 20px;
            background: #fafafa;
            transition: all 0.3s ease;
            position: relative;
        }
        
        .node.highlight-target {
            border: 2px solid #ff4d4f;
            background: #fff2f0;
            box-shadow: 0 2px 8px rgba(255, 77, 79, 0.2);
        }
        
        .node.highlight-upstream {
            border: 2px solid #1890ff;
            background: #f0f8ff;
            box-shadow: 0 2px 8px rgba(24, 144, 255, 0.2);
        }
        
        .node.highlight-selected {
            border: 2px solid #52c41a;
            background: #f6ffed;
            box-shadow: 0 2px 8px rgba(82, 196, 26, 0.2);
        }
        
        .node-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px;
        }
        
        .node-type-select {
            border: 1px solid #d9d9d9;
            padding: 8px 12px;
            border-radius: 6px;
            font-size: 14px;
            background: white;
            min-width: 140px;
            cursor: pointer;
        }
        
        .node-actions {
            display: flex;
            gap: 8px;
        }
        
        .node-actions button {
            padding: 6px 12px;
            border: 1px solid #d9d9d9;
            background: white;
            cursor: pointer;
            border-radius: 4px;
            font-size: 12px;
            font-weight: 500;
            transition: all 0.3s;
        }
        
        .node-actions button:hover {
            border-color: #1890ff;
            color: #1890ff;
        }
        
        /* Parameter Blocks */
        .params-container {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 16px;
        }
        
        .param-block {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 10px 14px;
            background: white;
            border: 1px solid #e8e8e8;
            border-radius: 6px;
            min-width: 220px;
            transition: border-color 0.3s;
        }
        
        .param-block:hover {
            border-color: #1890ff;
        }
        
        .param-type-select {
            border: 1px solid #d9d9d9;
            padding: 6px 8px;
            border-radius: 4px;
            font-size: 12px;
            background: white;
            min-width: 90px;
            cursor: pointer;
        }
        
        .param-value-select {
            border: 1px solid #d9d9d9;
            padding: 6px 8px;
            border-radius: 4px;
            font-size: 12px;
            background: white;
            flex: 1;
            min-width: 110px;
            cursor: pointer;
        }
        
        .param-remove {
            background: #ff4d4f;
            color: white;
            border: none;
            border-radius: 4px;
            padding: 4px 8px;
            cursor: pointer;
            font-size: 12px;
            transition: background 0.3s;
        }
        
        .param-remove:hover {
            background: #ff7875;
        }
        
        .add-param-btn {
            background: #f5f5f5;
            border: 1px dashed #d9d9d9;
            padding: 10px 16px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 13px;
            color: #666;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }
        
        .add-param-btn:hover {
            border-color: #1890ff;
            color: #1890ff;
            background: #f0f8ff;
        }
        
        /* Add Node Button */
        .add-node-row {
            text-align: center;
            margin: 16px 0;
        }
        
        .add-node-btn {
            background: #f5f5f5;
            border: 2px dashed #d9d9d9;
            padding: 14px 24px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            color: #666;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            transition: all 0.3s;
            font-weight: 500;
        }
        
        .add-node-btn:hover {
            border-color: #1890ff;
            color: #1890ff;
            background: #f0f8ff;
            transform: translateY(-1px);
        }
        
        /* Step Footer */
        .step-footer {
            margin-top: 24px;
            padding-top: 20px;
            border-top: 1px solid #f0f0f0;
        }
        
        /* Add Step Button */
        .add-step-final {
            background: #f5f5f5;
            border: 2px dashed #d9d9d9;
            padding: 24px;
            border-radius: 12px;
            cursor: pointer;
            text-align: center;
            color: #666;
            margin: 24px 0;
            transition: all 0.3s;
            font-weight: 500;
        }
        
        .add-step-final:hover {
            border-color: #1890ff;
            color: #1890ff;
            background: #f0f8ff;
            transform: translateY(-1px);
        }
        
        /* Execution Results */
        .execution-results {
            margin-top: 20px;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 8px;
            border-left: 4px solid #1890ff;
        }
        
        .results-title {
            font-weight: 600;
            margin-bottom: 12px;
            color: #333;
            font-size: 14px;
        }
        
        .result-item {
            padding: 8px 12px;
            margin-bottom: 6px;
            background: white;
            border-radius: 4px;
            font-family: 'Monaco', 'Menlo', monospace;
            font-size: 12px;
            border-left: 3px solid #52c41a;
        }

        /* Node Name Badge */
        .node-name-badge {
            font-size: 12px;
            color: #666;
            margin-left: 12px;
            padding: 4px 8px;
            background: #f0f0f0;
            border-radius: 4px;
            font-family: 'Monaco', 'Menlo', monospace;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .container {
                padding: 12px;
            }
            
            .bundle-header {
                flex-direction: column;
                gap: 16px;
                align-items: flex-start;
            }
            
            .step-title-input {
                width: 100%;
            }
            
            .search-box {
                flex-direction: column;
            }
            
            .param-block {
                min-width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="bundle-header">
            <div style="flex: 1;">
                <input type="text" class="step-title-input" value="Daily Data Processing Flow" id="bundleName">
                <div style="font-size: 13px; color: #666; margin-top: 8px; line-height: 1.4;">
                    Workflow Orchestrator - Drag steps to reorder • Click nodes to configure parameters
                </div>
            </div>
            <div class="action-buttons">
                <button onclick="saveBundle()">💾 Save</button>
                <button class="primary" onclick="runBundle()">🚀 Run</button>
            </div>
        </div>

        <!-- Search Bar -->
        <div class="search-container">
            <div class="search-box">
                <input type="text" class="search-input" id="searchInput" placeholder="Search for nodes (e.g., report1, python3.2, spark2.1)">
                <button class="search-btn" onclick="searchLineage()">🔍 Search Lineage</button>
            </div>
            <div id="lineageResults" class="lineage-results">
                <!-- Lineage results will be displayed here -->
            </div>
        </div>
        
        <!-- Step Container -->
        <div id="stepsContainer"></div>
        
        <!-- Add Step Button -->
        <div class="add-step-final" onclick="addStep()">
            <span>+ Add Step</span>
        </div>
    </div>

    <script>
        // Sample lineage data
        const lineageData = {
            "report1": {
                upstream: ["python3.2", "spark3.1", "python2.2", "spark2.1"],
                description: "Report 1 depends on multiple Python and Spark jobs"
            },
            "report3": {
                upstream: ["python3.2", "spark3.1", "python2.2", "spark2.1"],
                description: "Report 3 has the same upstream dependencies as Report 1"
            },
            "python3.2": {
                upstream: ["data_source_1"],
                description: "Python job processing data source 1"
            },
            "spark3.1": {
                upstream: ["data_source_2"],
                description: "Spark job processing data source 2"
            },
            "python2.2": {
                upstream: ["data_source_3"],
                description: "Python job processing data source 3"
            },
            "spark2.1": {
                upstream: ["data_source_4"],
                description: "Spark job processing data source 4"
            }
        };

        // Data model
        let bundleData = {
            name: "Daily Data Processing Flow",
            steps: [
                {
                    id: "step1",
                    name: "Step 1: Data Ingestion & Cleaning",
                    order: 1,
                    nodes: [
                        {
                            id: "node1",
                            type: "trifacta",
                            name: "data_cleaning",
                            params: [
                                { type: "command", value: "return Trifacta" },
                                { type: "flowId", value: "3413" },
                                { type: "scheduleType", value: "daily" }
                            ]
                        }
                    ]
                },
                {
                    id: "step2", 
                    name: "Step 2: Model Execution",
                    order: 2,
                    nodes: [
                        {
                            id: "node2",
                            type: "python",
                            name: "python3.2",
                            params: [
                                { type: "command", value: "rerun python" },
                                { type: "scriptName", value: "model_v3.py" },
                                { type: "inputDate", value: "2025-09-22" },
                                { type: "executionHost", value: "10.238.xxx.xxx" }
                            ]
                        },
                        {
                            id: "node3",
                            type: "python", 
                            name: "python2.2",
                            params: [
                                { type: "command", value: "rerun python" },
                                { type: "scriptName", value: "model_v2.py" },
                                { type: "inputDate", value: "2025-09-22" },
                                { type: "executionHost", value: "10.238.xxx.xxx" }
                            ]
                        }
                    ]
                },
                {
                    id: "step3",
                    name: "Step 3: Spark Processing",
                    order: 3,
                    nodes: [
                        {
                            id: "node4",
                            type: "spark",
                            name: "spark3.1",
                            params: [
                                { type: "command", value: "run spark" },
                                { type: "jobName", value: "spark_etl_v3" }
                            ]
                        },
                        {
                            id: "node5",
                            type: "spark",
                            name: "spark2.1", 
                            params: [
                                { type: "command", value: "run spark" },
                                { type: "jobName", value: "spark_etl_v2" }
                            ]
                        }
                    ]
                },
                {
                    id: "step4",
                    name: "Step 4: Report Generation",
                    order: 4,
                    nodes: [
                        {
                            id: "node6",
                            type: "report",
                            name: "report1",
                            params: [
                                { type: "command", value: "generate report" },
                                { type: "reportType", value: "daily" }
                            ]
                        },
                        {
                            id: "node7",
                            type: "report",
                            name: "report3",
                            params: [
                                { type: "command", value: "generate report" },
                                { type: "reportType", value: "daily" }
                            ]
                        }
                    ]
                }
            ]
        };

        // Parameter templates
        const paramTemplates = {
            trifacta: {
                command: { label: "Command", options: ["return Trifacta", "execute Trifacta", "run Trifacta"] },
                flowId: { label: "Flow ID", options: [] },
                scheduleType: { label: "Schedule", options: ["daily", "hourly", "weekly", "monthly"] }
            },
            python: {
                command: { label: "Command", options: ["rerun python", "execute python", "run python"] },
                scriptName: { label: "Script Name", options: [] },
                inputDate: { label: "Input Date", options: [] },
                executionHost: { label: "Execution Host", options: [] }
            },
            spark: {
                command: { label: "Command", options: ["run spark", "execute spark", "submit spark"] },
                jobName: { label: "Job Name", options: [] }
            },
            report: {
                command: { label: "Command", options: ["generate report", "rerun report"] },
                reportType: { label: "Report Type", options: ["daily", "weekly", "monthly", "quarterly"] }
            }
        };

        // Available parameter types
        const availableParamTypes = {
            trifacta: ["command", "flowId", "scheduleType"],
            python: ["command", "scriptName", "inputDate", "executionHost"],
            spark: ["command", "jobName"],
            report: ["command", "reportType"]
        };

        // Global variables
        let dragSource = null;
        let dragIndex = null;
        let selectedUpstreamNodes = new Set();

        // Initialize application
        document.addEventListener('DOMContentLoaded', function() {
            renderSteps();
            initDragAndDrop();
            
            // Add Enter key support for search
            document.getElementById('searchInput').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    searchLineage();
                }
            });
        });

        // Search lineage function
        function searchLineage() {
            const searchTerm = document.getElementById('searchInput').value.toLowerCase().trim();
            const resultsContainer = document.getElementById('lineageResults');
            
            if (!searchTerm) {
                alert('Please enter a node name to search');
                return;
            }

            // Clear previous highlights and selections
            clearHighlights();
            selectedUpstreamNodes.clear();

            if (lineageData[searchTerm]) {
                const lineage = lineageData[searchTerm];
                resultsContainer.style.display = 'block';
                resultsContainer.innerHTML = `
                    <div class="lineage-title">📊 Lineage for: <strong>${searchTerm}</strong></div>
                    <div class="lineage-path">
                        <strong>Upstream Dependencies:</strong><br>
                        <div style="margin-top: 8px;">
                            ${lineage.upstream.map(node => 
                                `<span class="upstream-item" onclick="selectUpstreamNode('${node}')">${node}</span>`
                            ).join(' ')}
                        </div>
                    </div>
                    <div style="margin-bottom: 12px;"><strong>Description:</strong> ${lineage.description}</div>
                    <button class="run-selected-btn" onclick="runSelectedUpstream('${searchTerm}')">
                        🚀 Run Selected Upstream & Rerun ${searchTerm}
                    </button>
                    <div style="margin-top: 12px; font-size: 13px; color: #666;">
                        Selected: <span id="selectedCount">0</span> nodes • Click nodes above to select/deselect
                    </div>
                `;

                // Highlight the searched node and its upstream
                highlightNode(searchTerm, 'target');
                lineage.upstream.forEach(node => {
                    highlightNode(node, 'upstream');
                });
                
                updateSelectedCount();
            } else {
                resultsContainer.style.display = 'block';
                resultsContainer.innerHTML = `
                    <div class="lineage-title">❌ No lineage found for: <strong>${searchTerm}</strong></div>
                    <div style="margin-top: 8px;">
                        <strong>Available nodes:</strong> ${Object.keys(lineageData).join(', ')}
                    </div>
                `;
            }
        }

        // Highlight nodes in the workflow
        function highlightNode(nodeName, type = 'target') {
            const allNodes = document.querySelectorAll('.node');
            allNodes.forEach(node => {
                const nodeNameElement = node.querySelector('[data-node-name]');
                if (nodeNameElement && nodeNameElement.getAttribute('data-node-name') === nodeName) {
                    node.classList.remove('highlight-target', 'highlight-upstream', 'highlight-selected');
                    
                    if (type === 'target') {
                        node.classList.add('highlight-target');
                    } else if (type === 'upstream') {
                        node.classList.add('highlight-upstream');
                    }
                }
            });
        }

        // Clear all highlights
        function clearHighlights() {
            const allNodes = document.querySelectorAll('.node');
            allNodes.forEach(node => {
                node.classList.remove('highlight-target', 'highlight-upstream', 'highlight-selected');
            });
            selectedUpstreamNodes.clear();
            updateSelectedCount();
        }

        // Select upstream node for execution
        function selectUpstreamNode(nodeName) {
            const upstreamItem = event.target;
            
            if (selectedUpstreamNodes.has(nodeName)) {
                selectedUpstreamNodes.delete(nodeName);
                upstreamItem.classList.remove('selected');
            } else {
                selectedUpstreamNodes.add(nodeName);
                upstreamItem.classList.add('selected');
            }
            updateSelectedCount();
            
            // Update node highlighting
            const allNodes = document.querySelectorAll('.node');
            allNodes.forEach(node => {
                const nodeNameElement = node.querySelector('[data-node-name]');
                if (nodeNameElement && nodeNameElement.getAttribute('data-node-name') === nodeName) {
                    node.classList.remove('highlight-selected');
                    if (selectedUpstreamNodes.has(nodeName)) {
                        node.classList.add('highlight-selected');
                    } else {
                        node.classList.add('highlight-upstream');
                    }
                }
            });
        }

        // Update selected count display
        function updateSelectedCount() {
            const countElement = document.getElementById('selectedCount');
            if (countElement) {
                countElement.textContent = selectedUpstreamNodes.size;
            }
        }

        // Run selected upstream nodes and rerun target
        function runSelectedUpstream(targetNode) {
            if (selectedUpstreamNodes.size === 0) {
                alert('Please select at least one upstream node to run');
                return;
            }

            const selectedNodes = Array.from(selectedUpstreamNodes).join(', ');
            const confirmation = confirm(`Are you sure you want to run:\n\nSelected upstream: ${selectedNodes}\nThen rerun: ${targetNode}\n\nThis will execute the selected workflow steps.`);
            
            if (confirmation) {
                alert(`✅ Execution started!\n\nRunning: ${selectedNodes}\nThen rerunning: ${targetNode}\n\nCheck execution logs for progress.`);
                
                // Here you would implement the actual execution logic
                console.log('Running upstream:', selectedUpstreamNodes);
                console.log('Rerunning target:', targetNode);
                
                // Simulate execution results
                setTimeout(() => {
                    alert('🎉 Execution completed successfully!');
                }, 1000);
            }
        }

        // Render all Steps
        function renderSteps() {
            const container = document.getElementById('stepsContainer');
            container.innerHTML = '';

            bundleData.steps.forEach((step, index) => {
                const stepDiv = document.createElement('div');
                stepDiv.className = 'step';
                stepDiv.setAttribute('data-step-id', step.id);
                stepDiv.setAttribute('draggable', 'true');
                
                stepDiv.innerHTML = `
                    <div class="step-header">
                        <input type="text" class="step-title-input" value="${step.name}" 
                               onchange="updateStepName('${step.id}', this.value)">
                        <div class="step-order">${step.order}</div>
                    </div>
                    
                    <div class="nodes-container">
                        ${step.nodes.map(node => `
                            <div class="node">
                                <div class="node-header">
                                    <select class="node-type-select" onchange="updateNodeType('${step.id}', '${node.id}', this.value)">
                                        <option value="trifacta" ${node.type === 'trifacta' ? 'selected' : ''}>Trifacta</option>
                                        <option value="python" ${node.type === 'python' ? 'selected' : ''}>Python</option>
                                        <option value="spark" ${node.type === 'spark' ? 'selected' : ''}>Spark</option>
                                        <option value="report" ${node.type === 'report' ? 'selected' : ''}>Report</option>
                                    </select>
                                    <div class="node-name-badge" data-node-name="${node.name}">
                                        ${node.name}
                                    </div>
                                    <div class="node-actions">
                                        <button onclick="cloneNode('${step.id}', '${node.id}')">📋 Clone</button>
                                        <button onclick="deleteNode('${step.id}', '${node.id}')">🗑️ Delete</button>
                                    </div>
                                </div>
                                
                                <div class="params-container" id="params-${node.id}">
                                    ${renderNodeParams(node)}
                                </div>
                                
                                <div class="add-param-btn" onclick="addParam('${step.id}', '${node.id}')">
                                    ➕ Add Parameter
                                </div>
                            </div>
                        `).join('')}
                    </div>
                    
                    <div class="add-node-row">
                        <div class="add-node-btn" onclick="addNode('${step.id}')">
                            ➕ Add Node
                        </div>
                    </div>
                    
                    <div class="step-footer">
                        <div class="execution-results">
                            <div class="results-title">Execution Results</div>
                            ${renderStepResults(step)}
                        </div>
                    </div>
                `;
                
                container.appendChild(stepDiv);
            });
        }

        // Render Node parameters
        function renderNodeParams(node) {
            return node.params.map((param, paramIndex) => {
                const template = paramTemplates[node.type]?.[param.type] || { label: param.type, options: [] };
                const availableTypes = availableParamTypes[node.type] || [];
                const unusedTypes = availableTypes.filter(type => 
                    !node.params.some(p => p.type === type) || type === param.type
                );
                
                return `
                    <div class="param-block">
                        <select class="param-type-select" onchange="updateParamType('${node.id}', ${paramIndex}, this.value)">
                            ${unusedTypes.map(type => `
                                <option value="${type}" ${type === param.type ? 'selected' : ''}>
                                    ${paramTemplates[node.type]?.[type]?.label || type}
                                </option>
                            `).join('')}
                        </select>
                        ${template.options && template.options.length > 0 ? `
                            <select class="param-value-select" onchange="updateParamValue('${node.id}', ${paramIndex}, this.value)">
                                ${template.options.map(opt => `
                                    <option value="${opt}" ${opt === param.value ? 'selected' : ''}>${opt}</option>
                                `).join('')}
                            </select>
                        ` : `
                            <input type="text" class="param-value-select" value="${param.value}" 
                                   onchange="updateParamValue('${node.id}', ${paramIndex}, this.value)" 
                                   placeholder="Enter value">
                        `}
                        <button class="param-remove" onclick="removeParam('${node.id}', ${paramIndex})">×</button>
                    </div>
                `;
            }).join('');
        }

        // Render Step execution results
        function renderStepResults(step) {
            return step.nodes.map(node => {
                const paramsText = node.params.map(p => `${p.type}: ${p.value}`).join(', ');
                return `<div class="result-item">${node.type} - ${paramsText}</div>`;
            }).join('');
        }

        // Initialize drag and drop
        function initDragAndDrop() {
            const container = document.getElementById('stepsContainer');
            
            container.addEventListener('dragstart', function(e) {
                if (e.target.classList.contains('step')) {
                    dragSource = e.target;
                    dragIndex = Array.from(container.children).indexOf(dragSource);
                    e.target.classList.add('dragging');
                    e.dataTransfer.effectAllowed = 'move';
                }
            });
            
            container.addEventListener('dragover', function(e) {
                e.preventDefault();
                const afterElement = getDragAfterElement(container, e.clientY);
                const draggable = document.querySelector('.step.dragging');
                if (draggable) {
                    if (afterElement == null) {
                        container.appendChild(draggable);
                    } else {
                        container.insertBefore(draggable, afterElement);
                    }
                }
            });
            
            container.addEventListener('dragend', function(e) {
                if (e.target.classList.contains('step')) {
                    e.target.classList.remove('dragging');
                    updateStepOrder();
                }
            });
        }

        // Get drag after element
        function getDragAfterElement(container, y) {
            const draggableElements = [...container.querySelectorAll('.step:not(.dragging)')];
            
            return draggableElements.reduce((closest, child) => {
                const box = child.getBoundingClientRect();
                const offset = y - box.top - box.height / 2;
                if (offset < 0 && offset > closest.offset) {
                    return { offset: offset, element: child };
                } else {
                    return closest;
                }
            }, { offset: Number.NEGATIVE_INFINITY }).element;
        }

        // Update Step order after drag
        function updateStepOrder() {
            const container = document.getElementById('stepsContainer');
            const steps = Array.from(container.querySelectorAll('.step'));
            
            steps.forEach((stepElement, index) => {
                const stepId = stepElement.getAttribute('data-step-id');
                const step = bundleData.steps.find(s => s.id === stepId);
                if (step) {
                    step.order = index + 1;
                    step.name = step.name.replace(/Step \d+:/, `Step ${index + 1}:`);
                }
            });
            
            // Reorder the data array
            bundleData.steps.sort((a, b) => a.order - b.order);
            renderSteps();
            initDragAndDrop();
        }

        // Update Step name
        function updateStepName(stepId, newName) {
            const step = bundleData.steps.find(s => s.id === stepId);
            if (step) {
                step.name = newName;
            }
        }

        // Update Node type
        function updateNodeType(stepId, nodeId, newType) {
            const node = findNode(nodeId);
            if (node) {
                node.type = newType;
                // Reset parameters but keep the first one
                if (node.params.length > 0) {
                    const firstParam = node.params[0];
                    node.params = [{
                        type: "command",
                        value: firstParam.value
                    }];
                } else {
                    node.params = [{ type: "command", value: "" }];
                }
                renderSteps();
                initDragAndDrop();
            }
        }

        // Update parameter type
        function updateParamType(nodeId, paramIndex, newType) {
            const node = findNode(nodeId);
            if (node && node.params[paramIndex]) {
                node.params[paramIndex].type = newType;
                const template = paramTemplates[node.type]?.[newType];
                if (template && template.options && template.options.length > 0) {
                    node.params[paramIndex].value = template.options[0];
                } else {
                    node.params[param
