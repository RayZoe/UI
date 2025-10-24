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

        .bundle-list {
            display: grid;
            gap: 16px;
            margin-bottom: 30px;
        }

        .bundle-card {
            background: white;
            border-radius: 8px;
            padding: 20px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            border-left: 4px solid #3498db;
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .bundle-card:hover {
            box-shadow: 0 2px 8px rgba(0,0,0,0.15);
        }

        .bundle-title {
            font-size: 16px;
            font-weight: 600;
            color: #2c3e50;
            margin-bottom: 4px;
        }

        .bundle-description {
            color: #6c757d;
            font-size: 13px;
            line-height: 1.4;
        }

        .bundle-meta {
            display: flex;
            gap: 16px;
            font-size: 12px;
            color: #6c757d;
            margin-top: 8px;
        }

        .bundle-actions {
            display: flex;
            gap: 8px;
            margin-top: 12px;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .bundle-card:hover .bundle-actions {
            opacity: 1;
        }

        .editor-container {
            display: none;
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
            gap: 12px;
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
            position: relative;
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

        .dependency-arrow {
            position: absolute;
            top: -8px;
            left: 50%;
            transform: translateX(-50%);
            color: #3498db;
            font-size: 10px;
        }

        .dependency-line {
            position: absolute;
            background: #3498db;
            height: 1px;
            pointer-events: none;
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
            max-width: 800px;
            margin: 0 auto;
        }

        .step-card {
            background: white;
            border-radius: 8px;
            padding: 20px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            border-left: 4px solid #3498db;
        }

        .step-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px;
            padding-bottom: 12px;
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
            gap: 12px;
            margin-bottom: 16px;
        }

        .node-card {
            border: 1px solid #e9ecef;
            border-radius: 6px;
            padding: 12px;
            background: #fafafa;
        }

        .node-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 8px;
        }

        .node-title {
            font-weight: 600;
            color: #2c3e50;
            font-size: 14px;
        }

        .node-actions {
            display: flex;
            gap: 4px;
        }

        .params-container {
            margin-bottom: 8px;
        }

        .param-row {
            display: flex;
            gap: 12px;
            margin-bottom: 8px;
            align-items: center;
        }

        .param-label {
            min-width: 100px;
            font-weight: 500;
            color: #2c3e50;
            font-size: 13px;
        }

        .config-input, .config-select, .config-date {
            flex: 1;
            padding: 6px 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 13px;
        }

        .config-readonly {
            background: #f8f9fa;
            color: #6c757d;
            border: 1px solid #e9ecef;
            cursor: not-allowed;
        }

        .add-param-section {
            margin-top: 8px;
            padding: 8px;
            background: #f8f9fa;
            border-radius: 4px;
            border: 1px dashed #dee2e6;
        }

        .param-type-select {
            width: 120px;
            padding: 4px 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 12px;
            margin-right: 8px;
        }

        .add-param-btn {
            background: #3498db;
            color: white;
            border: none;
            padding: 4px 8px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 12px;
        }

        .add-node-btn {
            background: #f8f9fa;
            border: 1px dashed #dee2e6;
            padding: 10px;
            border-radius: 6px;
            cursor: pointer;
            text-align: center;
            color: #6c757d;
            transition: all 0.3s ease;
            font-size: 13px;
        }

        .add-node-btn:hover {
            border-color: #3498db;
            color: #3498db;
            background: #f0f8ff;
        }

        .execution-results {
            margin-top: 16px;
            padding: 12px;
            background: #f8f9fa;
            border-radius: 6px;
            border-left: 4px solid #3498db;
            display: none;
        }

        .results-title {
            font-weight: 600;
            margin-bottom: 8px;
            color: #2c3e50;
            font-size: 14px;
        }

        .result-item {
            padding: 6px 8px;
            margin-bottom: 4px;
            background: white;
            border-radius: 4px;
            font-family: 'Monaco', 'Menlo', monospace;
            font-size: 11px;
            border-left: 3px solid #27ae60;
        }

        .status-pending { color: #f39c12; }
        .status-running { color: #3498db; }
        .status-success { color: #27ae60; }
        .status-failed { color: #e74c3c; }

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

        /* 血缘关系图样式 */
        .lineage-graph {
            position: relative;
            min-height: 200px;
        }

        .graph-node {
            position: absolute;
            padding: 8px 12px;
            background: white;
            border: 1px solid #e9ecef;
            border-radius: 4px;
            font-size: 11px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: center;
            min-width: 100px;
        }

        .graph-node:hover {
            border-color: #3498db;
            background: #f0f8ff;
        }

        .graph-node.selected {
            border-color: #27ae60;
            background: #f0fff4;
            font-weight: 600;
        }

        .graph-node.target {
            border-color: #e74c3c;
            background: #fff0f0;
            font-weight: 600;
        }

        .graph-arrow {
            position: absolute;
            background: #3498db;
            pointer-events: none;
            z-index: -1;
        }

        .graph-arrow::after {
            content: '';
            position: absolute;
            width: 0;
            height: 0;
            border-left: 4px solid transparent;
            border-right: 4px solid transparent;
            border-top: 6px solid #3498db;
            bottom: -3px;
            left: 50%;
            transform: translateX(-50%);
        }
    </style>
</head>
<body>
    <div class="container">
        <div id="bundleListView">
            <div class="header">
                <h1>Workflow Bundles</h1>
                <div class="action-buttons">
                    <button class="btn btn-primary" onclick="showEditor()">
                        Create New Bundle
                    </button>
                </div>
            </div>

            <div class="bundle-list" id="bundleListContainer">
                <!-- Bundles will be dynamically rendered here -->
            </div>
        </div>

        <div id="bundleEditorView" class="editor-container">
            <div class="editor-header">
                <h2 id="editorTitle">Create New Bundle</h2>
                <div class="action-buttons">
                    <button class="btn btn-secondary" onclick="showBundleList()">
                        Back to Bundles
                    </button>
                    <button class="btn btn-success" onclick="saveBundle()">
                        Save Bundle
                    </button>
                    <button class="btn btn-primary" onclick="runWorkflow()">
                        Run Workflow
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
        // 血缘数据 - 包含更复杂的依赖关系
        const lineageData = {
            "report1": {
                type: "tableau",
                upstream: ["xxxx1_1.py", "xxxx1_2.py", "xxxx_spark_job_1_1", "xxxx_spark_job_1_2"],
                description: "Daily sales dashboard"
            },
            "xxxx1_1.py": {
                type: "python",
                upstream: ["data_source_1", "config_file_1"],
                description: "Data transformation script 1.1"
            },
            "xxxx1_2.py": {
                type: "python", 
                upstream: ["data_source_2", "config_file_1"],
                description: "Data transformation script 1.2"
            },
            "xxxx_spark_job_1_1": {
                type: "spark",
                upstream: ["xxxx1_1.py", "xxxx1_2.py"],
                description: "Spark processing job 1.1"
            },
            "xxxx_spark_job_1_2": {
                type: "spark",
                upstream: ["xxxx1_1.py", "xxxx1_2.py"],
                description: "Spark processing job 1.2"
            },
            "data_source_1": {
                type: "database",
                upstream: [],
                description: "Raw customer data table 1"
            },
            "data_source_2": {
                type: "database",
                upstream: [],
                description: "Raw customer data table 2"
            },
            "config_file_1": {
                type: "config",
                upstream: [],
                description: "Configuration file"
            }
        };

        const parameterTypes = {
            "date": {
                label: "Date",
                values: [],
                type: "date"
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
            id: null,
            name: "New Bundle",
            steps: [],
            selectedNode: null
        };

        let savedBundles = [];

        function showBundleList() {
            document.getElementById('bundleListView').style.display = 'block';
            document.getElementById('bundleEditorView').style.display = 'none';
            renderBundleList();
        }

        function showEditor() {
            document.getElementById('bundleListView').style.display = 'none';
            document.getElementById('bundleEditorView').style.display = 'block';
            currentBundle = { 
                id: 'bundle_' + Date.now(),
                name: "New Bundle", 
                steps: [], 
                selectedNode: null 
            };
            updateEditorTitle();
            renderSteps();
        }

        function updateEditorTitle() {
            document.getElementById('editorTitle').textContent = currentBundle.name;
        }

        function renderBundleList() {
            const container = document.getElementById('bundleListContainer');
            if (savedBundles.length === 0) {
                container.innerHTML = '<div class="empty-state"><h3>No Bundles Created</h3><p>Create your first workflow bundle to get started</p></div>';
                return;
            }
            
            container.innerHTML = savedBundles.map(bundle => `
                <div class="bundle-card">
                    <div class="bundle-title">${bundle.name}</div>
                    <div class="bundle-description">${bundle.description}</div>
                    <div class="bundle-meta">
                        <span>${bundle.steps?.length || 0} steps</span>
                        <span>Last run: ${bundle.lastRun || 'Never'}</span>
                    </div>
                    <div class="bundle-actions">
                        <button class="btn btn-success btn-sm" onclick="runBundle('${bundle.id}')">Run</button>
                        <button class="btn btn-secondary btn-sm" onclick="editBundle('${bundle.id}')">Edit</button>
                        <button class="btn btn-danger btn-sm" onclick="deleteBundle('${bundle.id}')">Delete</button>
                    </div>
                </div>
            `).join('');
        }

        function editBundle(bundleId) {
            const bundle = savedBundles.find(b => b.id === bundleId);
            if (bundle) {
                currentBundle = JSON.parse(JSON.stringify(bundle));
                showEditor();
                updateEditorTitle();
                renderSteps();
            }
        }

        function runBundle(bundleId) {
            const bundle = savedBundles.find(b => b.id === bundleId);
            if (bundle) {
                alert(`Running bundle: ${bundle.name}\n\nExecution started. Check logs for progress.`);
            }
        }

        function deleteBundle(bundleId) {
            const bundle = savedBundles.find(b => b.id === bundleId);
            if (bundle && confirm(`Are you sure you want to delete "${bundle.name}"?`)) {
                savedBundles = savedBundles.filter(b => b.id !== bundleId);
                renderBundleList();
            }
        }

        function searchLineage() {
            const searchTerm = document.getElementById('searchInput').value.trim();
            const resultsContainer = document.getElementById('lineageResults');
            const addStepBtn = document.getElementById('addStepBtn');

            if (!searchTerm) {
                alert('Please enter a node name to search');
                return;
            }

            if (lineageData[searchTerm]) {
                resultsContainer.innerHTML = `
                    <div class="lineage-visualization">
                        <div class="lineage-title">Lineage for: ${searchTerm}</div>
                        <div class="lineage-graph" id="lineageGraph">
                            <!-- Graph will be rendered by JavaScript -->
                        </div>
                    </div>
                `;
                renderLineageGraph(searchTerm);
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

        function renderLineageGraph(targetNode) {
            const graphContainer = document.getElementById('lineageGraph');
            graphContainer.innerHTML = '';

            // 构建节点层级
            const levels = buildGraphLevels(targetNode);
            
            // 计算节点位置
            const nodePositions = calculateNodePositions(levels);
            
            // 渲染节点
            Object.entries(nodePositions).forEach(([nodeName, pos]) => {
                const node = lineageData[nodeName];
                const nodeElement = document.createElement('div');
                nodeElement.className = `graph-node ${nodeName === targetNode ? 'target' : ''}`;
                nodeElement.style.left = `${pos.x}px`;
                nodeElement.style.top = `${pos.y}px`;
                nodeElement.innerHTML = `
                    ${nodeName}
                    <span class="node-type">${node.type}</span>
                `;
                nodeElement.onclick = () => selectGraphNode(nodeName, nodeElement);
                graphContainer.appendChild(nodeElement);
            });

            // 渲染箭头
            renderArrows(nodePositions, targetNode);
        }

        function buildGraphLevels(targetNode) {
            const levels = {};
            const visited = new Set();

            function traverse(node, level) {
                if (visited.has(node)) return;
                visited.add(node);

                if (!levels[level]) levels[level] = [];
                levels[level].push(node);

                const upstream = lineageData[node]?.upstream || [];
                upstream.forEach(upNode => {
                    traverse(upNode, level + 1);
                });
            }

            traverse(targetNode, 0);
            return levels;
        }

        function calculateNodePositions(levels) {
            const positions = {};
            const levelHeight = 80;
            const nodeWidth = 120;
            const nodeHeight = 40;
            const horizontalSpacing = 20;

            Object.entries(levels).forEach(([level, nodes]) => {
                const levelNum = parseInt(level);
                const totalWidth = nodes.length * (nodeWidth + horizontalSpacing) - horizontalSpacing;
                const startX = (400 - totalWidth) / 2;

                nodes.forEach((node, index) => {
                    positions[node] = {
                        x: startX + index * (nodeWidth + horizontalSpacing),
                        y: 20 + levelNum * levelHeight,
                        width: nodeWidth,
                        height: nodeHeight
                    };
                });
            });

            return positions;
        }

        function renderArrows(positions, targetNode) {
            const graphContainer = document.getElementById('lineageGraph');

            Object.entries(positions).forEach(([nodeName, pos]) => {
                const node = lineageData[nodeName];
                if (node.upstream) {
                    node.upstream.forEach(upNode => {
                        if (positions[upNode]) {
                            const upPos = positions[upNode];
                            
                            // 计算箭头位置
                            const fromX = upPos.x + upPos.width / 2;
                            const fromY = upPos.y + upPos.height;
                            const toX = pos.x + pos.width / 2;
                            const toY = pos.y;
                            
                            // 创建箭头
                            const arrow = document.createElement('div');
                            arrow.className = 'graph-arrow';
                            
                            // 计算箭头长度和角度
                            const length = Math.sqrt(Math.pow(toX - fromX, 2) + Math.pow(toY - fromY, 2));
                            const angle = Math.atan2(toY - fromY, toX - fromX) * 180 / Math.PI;
                            
                            arrow.style.width = `${length}px`;
                            arrow.style.left = `${fromX}px`;
                            arrow.style.top = `${fromY}px`;
                            arrow.style.transform = `rotate(${angle}deg)`;
                            arrow.style.transformOrigin = '0 0';
                            
                            graphContainer.appendChild(arrow);
                        }
                    });
                }
            });
        }

        function selectGraphNode(nodeName, element) {
            document.querySelectorAll('.graph-node').forEach(node => {
                node.classList.remove('selected');
            });
            element.classList.add('selected');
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
            document.querySelectorAll('.graph-node').forEach(node => {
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
                const defaultValue = paramType === 'date' ? new Date().toISOString().split('T')[0] : parameterTypes[paramType].values[0];
                currentBundle.steps[stepIndex].nodes[nodeIndex].params[paramType] = defaultValue;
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

        function renderSteps() {
            const container = document.getElementById('stepsContainer');
            
            if (currentBundle.steps.length === 0) {
                container.innerHTML = '<div class="empty-state"><h3>No Steps Added</h3><p>Add steps from the lineage panel</p></div>';
                return;
            }

            container.innerHTML = currentBundle.steps.map((step, stepIndex) => `
                <div class="step-card">
                    <div class="step-header">
                        <div class="step-title">Step ${stepIndex + 1}</div>
                        <div class="step-actions">
                            <button class="btn btn-danger btn-sm" onclick="removeStep(${stepIndex})">Remove Step</button>
                        </div>
                    </div>
                    
                    <div class="nodes-container">
                        ${step.nodes.map((node, nodeIndex) => {
                            const customParams = Object.entries(node.params).filter(([key]) => !['fileName', 'type'].includes(key));
                            const availableParams = Object.keys(parameterTypes).filter(key => !node.params[key]);
                            
                            return `
                                <div class="node-card" data-step="${stepIndex}" data-node="${nodeIndex}">
                                    <div class="node-header">
                                        <div class="node-title">${node.nodeName}</div>
                                        <div class="node-actions">
                                            <button class="btn btn-secondary btn-sm" onclick="duplicateNode(${stepIndex}, ${nodeIndex})">Duplicate</button>
                                            <button class="btn btn-danger btn-sm" onclick="removeNode(${stepIndex}, ${nodeIndex})">Remove</button>
                                        </div>
                                    </div>
                                    
                                    <div class="params-container">
                                        <div class="param-row">
                                            <span class="param-label">Type:</span>
                                            <input type="text" class="config-input config-readonly" value="${node.params.type}" readonly>
                                        </div>
                                        <div class="param-row">
                                            <span class="param-label">File Name:</span>
                                            <input type="text" class="config-input config-readonly" value="${node.params.fileName}" readonly>
                                        </div>
                                        
                                        ${customParams.map(([key, value]) => {
                                            const paramConfig = parameterTypes[key];
                                            if (!paramConfig) return '';
                                            
                                            if (paramConfig.type === 'date') {
                                                return `
                                                    <div class="param-row">
                                                        <span class="param-label">${paramConfig.label}:</span>
                                                        <input type="date" class="config-date" 
                                                               value="${value}" 
                                                               onchange="updateNodeParam(${stepIndex}, ${nodeIndex}, '${key}', this.value)">
                                                        <button class="btn btn-danger btn-sm" onclick="removeParameter(${stepIndex}, ${nodeIndex}, '${key}')">Remove</button>
                                                    </div>
                                                `;
                                            } else {
                                                return `
                                                    <div class="param-row">
                                                        <span class="param-label">${paramConfig.label}:</span>
                                                        <select class="config-select" onchange="updateNodeParam(${stepIndex}, ${nodeIndex}, '${key}', this.value)">
                                                            ${paramConfig.values.map(opt => 
                                                                `<option value="${opt}" ${opt === value ? 'selected' : ''}>${opt}</option>`
                                                            ).join('')}
                                                        </select>
                                                        <button class="btn btn-danger btn-sm" onclick="removeParameter(${stepIndex}, ${nodeIndex}, '${key}')">Remove</button>
                                                    </div>
                                                `;
                                            }
                                        }).join('')}
                                    </div>
                                    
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
                            `;
                        }).join('')}
                        
                        <div class="add-node-btn" onclick="addNodeToStep(${stepIndex})">
                            + Add Node to this Step
                        </div>
                    </div>
                    
                    <div class="execution-results" id="results-${stepIndex}" style="display: none;">
                        <div class="results-title">Execution Results</div>
                        ${step.nodes.map(node => `
                            <div class="result-item">
                                ${node.nodeName}: <span class="status-${node.status}">${node.status.toUpperCase()}</span>
                            </div>
                        `).join('')}
                    </div>
                </div>
            `).join('');
        }

        function saveBundle() {
            if (currentBundle.steps.length === 0) {
                alert('Please add at least one step before saving');
                return;
            }

            const name = prompt('Enter bundle name:', currentBundle.name) || currentBundle.name;
            currentBundle.name = name;
            currentBundle.description = `Workflow with ${currentBundle.steps.length} steps`;
            currentBundle.lastRun = 'Never';
            
            const existingIndex = savedBundles.findIndex(b => b.id === currentBundle.id);
            if (existingIndex >= 0) {
                savedBundles[existingIndex] = JSON.parse(JSON.stringify(currentBundle));
            } else {
                savedBundles.push(JSON.parse
