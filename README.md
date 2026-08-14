# Bbj-AI-technical-Assistant-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Super AI Assistant</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
    body { font-family: 'Inter', sans-serif; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased min-h-screen flex flex-col md:flex-row">

  <div class="md:hidden flex items-center justify-between bg-slate-900 text-white p-4 border-b border-slate-800">
    <div class="flex items-center space-x-2">
      <div class="p-1.5 bg-indigo-600 rounded-lg">
        <i data-lucide="bot" class="w-6 h-6 text-white"></i>
      </div>
      <span class="font-bold text-lg tracking-wide">SuperAI</span>
    </div>
    <button id="mobile-menu-btn" class="p-1.5 focus:outline-none focus:ring-2 focus:ring-indigo-500 rounded-lg">
      <i data-lucide="menu" class="w-6 h-6"></i>
    </button>
  </div>

  <aside id="sidebar" class="hidden md:flex flex-col w-full md:w-64 bg-slate-900 text-slate-300 p-4 border-r border-slate-800 shrink-0">
    <div class="hidden md:flex items-center space-x-3 px-2 py-3 mb-6">
      <div class="p-2 bg-indigo-600 rounded-xl shadow-lg shadow-indigo-500/30">
        <i data-lucide="sparkles" class="w-6 h-6 text-white"></i>
      </div>
      <div>
        <h1 class="font-bold text-white tracking-wide text-lg leading-tight">Super AI</h1>
        <p class="text-xs text-slate-400">Workplace Automation</p>
      </div>
    </div>

    <nav class="space-y-1 flex-1">
      <button onclick="switchTab('dashboard')" id="nav-dashboard" class="nav-btn active flex items-center space-x-3 w-full px-3 py-2.5 rounded-xl font-medium text-sm transition-all bg-indigo-600 text-white">
        <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
        <span>Dashboard</span>
      </button>
      <button onclick="switchTab('email')" id="nav-email" class="nav-btn flex items-center space-x-3 w-full px-3 py-2.5 rounded-xl font-medium text-sm transition-all hover:bg-slate-800 hover:text-white">
        <i data-lucide="mail" class="w-5 h-5"></i>
        <span>Smart Email</span>
      </button>
      <button onclick="switchTab('notes')" id="nav-notes" class="nav-btn flex items-center space-x-3 w-full px-3 py-2.5 rounded-xl font-medium text-sm transition-all hover:bg-slate-800 hover:text-white">
        <i data-lucide="file-text" class="w-5 h-5"></i>
        <span>Meeting Summarizer</span>
      </button>
      <button onclick="switchTab('planner')" id="nav-planner" class="nav-btn flex items-center space-x-3 w-full px-3 py-2.5 rounded-xl font-medium text-sm transition-all hover:bg-slate-800 hover:text-white">
        <i data-lucide="check-square" class="w-5 h-5"></i>
        <span>Task Planner</span>
      </button>
    </nav>

    <div class="pt-4 mt-auto border-t border-slate-800">
      <div class="flex items-center space-x-3 px-2">
        <div class="w-9 h-9 rounded-full bg-indigo-500/20 text-indigo-400 flex items-center justify-center font-semibold text-sm">
          PRO
        </div>
        <div>
          <p class="text-sm font-medium text-white">Pro Workspace</p>
          <p class="text-xs text-slate-400">Unlimited Automation</p>
        </div>
      </div>
    </div>
  </aside>

  <main class="flex-1 p-4 md:p-8 overflow-y-auto max-w-7xl mx-auto w-full">
    
    <header class="flex justify-between items-center mb-8 pb-4 border-b border-slate-200">
      <div>
        <h2 id="page-title" class="text-2xl font-bold text-slate-900">Dashboard</h2>
        <p id="page-subtitle" class="text-sm text-slate-500">Welcome back! Manage your automated tasks and AI tools.</p>
      </div>
      <div class="flex items-center space-x-3">
        <span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-medium bg-emerald-100 text-emerald-800 border border-emerald-200">
          <span class="w-1.5 h-1.5 mr-1.5 rounded-full bg-emerald-500"></span>
          AI Engine Ready
        </span>
      </div>
    </header>

    <section id="tab-dashboard" class="tab-content space-y-6">
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
        <div class="p-5 bg-white rounded-2xl border border-slate-200/80 shadow-sm">
          <div class="flex items-center justify-between">
            <span class="text-sm font-medium text-slate-500">Emails Drafted</span>
            <div class="p-2 bg-blue-50 text-blue-600 rounded-lg"><i data-lucide="send" class="w-5 h-5"></i></div>
          </div>
          <p class="text-3xl font-bold text-slate-900 mt-3">24</p>
        </div>
        <div class="p-5 bg-white rounded-2xl border border-slate-200/80 shadow-sm">
          <div class="flex items-center justify-between">
            <span class="text-sm font-medium text-slate-500">Meetings Summarized</span>
            <div class="p-2 bg-purple-50 text-purple-600 rounded-lg"><i data-lucide="file-check" class="w-5 h-5"></i></div>
          </div>
          <p class="text-3xl font-bold text-slate-900 mt-3">12</p>
        </div>
        <div class="p-5 bg-white rounded-2xl border border-slate-200/80 shadow-sm">
          <div class="flex items-center justify-between">
            <span class="text-sm font-medium text-slate-500">Tasks Generated</span>
            <div class="p-2 bg-indigo-50 text-indigo-600 rounded-lg"><i data-lucide="list-todo" class="w-5 h-5"></i></div>
          </div>
          <p class="text-3xl font-bold text-slate-900 mt-3">48</p>
        </div>
      </div>

      <h3 class="text-lg font-semibold text-slate-900 pt-2">Quick AI Tools</h3>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div onclick="switchTab('email')" class="group p-6 bg-white rounded-2xl border border-slate-200/80 hover:border-indigo-500/50 hover:shadow-lg hover:shadow-indigo-500/5 transition-all cursor-pointer">
          <div class="w-12 h-12 bg-indigo-50 text-indigo-600 rounded-xl flex items-center justify-center mb-4 group-hover:bg-indigo-600 group-hover:text-white transition-colors">
            <i data-lucide="mail" class="w-6 h-6"></i>
          </div>
          <h4 class="font-bold text-slate-900 text-lg mb-1">Smart Email Generator</h4>
          <p class="text-sm text-slate-500 mb-4">Compose professional, tailored responses, follow-ups, and cold emails in seconds.</p>
          <span class="text-xs font-semibold text-indigo-600 flex items-center space-x-1 group-hover:translate-x-1 transition-transform">
            <span>Launch tool</span>
            <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
          </span>
        </div>

        <div onclick="switchTab('notes')" class="group p-6 bg-white rounded-2xl border border-slate-200/80 hover:border-indigo-500/50 hover:shadow-lg hover:shadow-indigo-500/5 transition-all cursor-pointer">
          <div class="w-12 h-12 bg-purple-50 text-purple-600 rounded-xl flex items-center justify-center mb-4 group-hover:bg-purple-600 group-hover:text-white transition-colors">
            <i data-lucide="file-text" class="w-6 h-6"></i>
          </div>
          <h4 class="font-bold text-slate-900 text-lg mb-1">Meeting Summarizer</h4>
          <p class="text-sm text-slate-500 mb-4">Turn raw transcriptions and meeting notes into structured summaries and action items.</p>
          <span class="text-xs font-semibold text-purple-600 flex items-center space-x-1 group-hover:translate-x-1 transition-transform">
            <span>Launch tool</span>
            <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
          </span>
        </div>

        <div onclick="switchTab('planner')" class="group p-6 bg-white rounded-2xl border border-slate-200/80 hover:border-indigo-500/50 hover:shadow-lg hover:shadow-indigo-500/5 transition-all cursor-pointer">
          <div class="w-12 h-12 bg-emerald-50 text-emerald-600 rounded-xl flex items-center justify-center mb-4 group-hover:bg-emerald-600 group-hover:text-white transition-colors">
            <i data-lucide="check-square" class="w-6 h-6"></i>
          </div>
          <h4 class="font-bold text-slate-900 text-lg mb-1">AI Task Planner</h4>
          <p class="text-sm text-slate-500 mb-4">Break down complex project goals into structured, actionable, step-by-step tasks.</p>
          <span class="text-xs font-semibold text-emerald-600 flex items-center space-x-1 group-hover:translate-x-1 transition-transform">
            <span>Launch tool</span>
            <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
          </span>
        </div>
      </div>
    </section>

    <section id="tab-email" class="tab-content hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm space-y-4">
          <h3 class="text-lg font-bold text-slate-900 border-b pb-3">Email Parameters</h3>
          
          <div>
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Recipient / Audience</label>
            <input type="text" id="email-recipient" placeholder="e.g., Client, Project Manager, Executive" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Tone of Voice</label>
            <select id="email-tone" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 bg-white">
              <option value="Professional & Polite">Professional & Polite</option>
              <option value="Direct & Concise">Direct & Concise</option>
              <option value="Friendly & Warm">Friendly & Warm</option>
              <option value="Persuasive & Urgent">Persuasive & Urgent</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Key Context / Points to Cover</label>
            <textarea id="email-context" rows="4" placeholder="e.g., Requesting a project update on the Q3 design deliverables by Friday." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
          </div>

          <button onclick="generateEmail()" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-medium py-2.5 rounded-xl transition-colors flex items-center justify-center space-x-2">
            <i data-lucide="wand-2" class="w-4 h-4"></i>
            <span>Generate Email</span>
          </button>
        </div>

        <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col">
          <div class="flex justify-between items-center border-b pb-3 mb-4">
            <h3 class="text-lg font-bold text-slate-900">Editable Generated Output</h3>
            <span class="text-xs text-slate-400">Click text to edit inline</span>
          </div>

          <div class="flex-1 space-y-4">
            <div>
              <label class="block text-xs font-semibold text-slate-400 uppercase mb-1">Subject Line</label>
              <input type="text" id="email-output-subject" placeholder="Generated subject will appear here..." class="w-full font-semibold text-slate-800 bg-slate-50 border border-slate-200 rounded-lg p-2.5 text-sm focus:bg-white focus:ring-2 focus:ring-indigo-500">
            </div>

            <div class="flex-1 flex flex-col">
              <label class="block text-xs font-semibold text-slate-400 uppercase mb-1">Email Body</label>
              <textarea id="email-output-body" rows="8" placeholder="Generated email content will appear here..." class="w-full flex-1 bg-slate-50 border border-slate-200 rounded-lg p-3 text-sm focus:bg-white focus:ring-2 focus:ring-indigo-500 text-slate-700 leading-relaxed"></textarea>
            </div>
          </div>

          <div class="pt-4 mt-4 border-t flex justify-end space-x-3">
            <button onclick="copyToClipboard('email-output-body')" class="px-4 py-2 border border-slate-200 text-slate-700 hover:bg-slate-50 rounded-xl text-sm font-medium transition-colors flex items-center space-x-2">
              <i data-lucide="copy" class="w-4 h-4"></i>
              <span>Copy Body</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <section id="tab-notes" class="tab-content hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm space-y-4">
          <h3 class="text-lg font-bold text-slate-900 border-b pb-3">Raw Notes or Transcript</h3>
          <div>
            <textarea id="notes-input" rows="10" placeholder="Paste unformatted meeting notes or transcript here..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
          </div>
          <button onclick="summarizeNotes()" class="w-full bg-purple-600 hover:bg-purple-700 text-white font-medium py-2.5 rounded-xl transition-colors flex items-center justify-center space-x-2">
            <i data-lucide="sparkles" class="w-4 h-4"></i>
            <span>Summarize & Extract Actions</span>
          </button>
        </div>

        <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col space-y-4">
          <div class="border-b pb-3 flex justify-between items-center">
            <h3 class="text-lg font-bold text-slate-900">Structured Summary</h3>
            <span class="text-xs text-slate-400">Editable Fields</span>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-400 uppercase mb-1">Executive Summary</label>
            <textarea id="notes-output-summary" rows="3" placeholder="Summary will appear here..." class="w-full bg-slate-50 border border-slate-200 rounded-lg p-3 text-sm focus:bg-white focus:ring-2 focus:ring-purple-500 text-slate-700"></textarea>
          </div>

          <div class="flex-1">
            <label class="block text-xs font-semibold text-slate-400 uppercase mb-1">Key Action Items</label>
            <textarea id="notes-output-actions" rows="5" placeholder="- Action item 1..." class="w-full bg-slate-50 border border-slate-200 rounded-lg p-3 text-sm focus:bg-white focus:ring-2 focus:ring-purple-500 text-slate-700 font-mono"></textarea>
          </div>
        </div>
      </div>
    </section>

    <section id="tab-planner" class="tab-content hidden space-y-6">
      <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm space-y-4">
        <h3 class="text-lg font-bold text-slate-900 border-b pb-3">Project Goal</h3>
        <div class="flex flex-col sm:flex-row gap-3">
          <input type="text" id="planner-input" placeholder="e.g., Launch new marketing landing page for product update" class="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500">
          <button onclick="generatePlan()" class="bg-emerald-600 hover:bg-emerald-700 text-white font-medium px-6 py-2.5 rounded-xl transition-colors flex items-center justify-center space-x-2 shrink-0">
            <i data-lucide="play" class="w-4 h-4"></i>
            <span>Generate Plan</span>
          </button>
        </div>
      </div>

      <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm">
        <div class="flex justify-between items-center border-b pb-3 mb-4">
          <h3 class="text-lg font-bold text-slate-900">Action Plan & Tasks</h3>
          <span id="task-count" class="text-xs font-semibold text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-full">0 Tasks</span>
        </div>

        <div id="planner-tasks" class="space-y-3">
          <p class="text-sm text-slate-400 text-center py-8">Enter a goal above to generate a structured step-by-step task breakdown.</p>
        </div>
      </div>
    </section>

  </main>

  <script>
    // Initialize Icons
    lucide.createIcons();

    // Responsive Mobile Menu Toggle
    const mobileBtn = document.getElementById('mobile-menu-btn');
    const sidebar = document.getElementById('sidebar');
    
    mobileBtn.addEventListener('click', () => {
      sidebar.classList.toggle('hidden');
    });

    // Tab Navigation Logic
    function switchTab(tabId) {
      // Update Tab Content Visibility
      document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
      document.getElementById(`tab-${tabId}`).classList.remove('hidden');

      // Update Nav Buttons
      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.remove('bg-indigo-600', 'text-white');
        btn.classList.add('hover:bg-slate-800', 'hover:text-white');
      });
      const activeBtn = document.getElementById(`nav-${tabId}`);
      if(activeBtn) {
        activeBtn.classList.add('bg-indigo-600', 'text-white');
        activeBtn.classList.remove('hover:bg-slate-800', 'hover:text-white');
      }

      // Update Titles
      const titles = {
        'dashboard': ['Dashboard', 'Welcome back! Manage your automated tasks and AI tools.'],
        'email': ['Smart Email Generator', 'Quickly generate structured, contextual emails.'],
        'notes': ['Meeting Summarizer', 'Transform raw meeting transcripts into actionable summaries.'],
        'planner': ['AI Task Planner', 'Break down high-level project goals into actionable steps.']
      };
      
      document.getElementById('page-title').innerText = titles[tabId][0];
      document.getElementById('page-subtitle').innerText = titles[tabId][1];

      // Close mobile sidebar on selection
      if (window.innerWidth < 768) {
        sidebar.classList.add('hidden');
      }
    }

    // Generator logic
    function generateEmail() {
      const recipient = document.getElementById('email-recipient').value || 'Team Member';
      const tone = document.getElementById('email-tone').value;
      const context = document.getElementById('email-context').value || 'following up on our latest project status';

      document.getElementById('email-output-subject').value = `Update: ${context.substring(0, 30)}...`;
      document.getElementById('email-output-body').value = `Hi ${recipient},\n\nI hope this email finds you well.\n\nI am reaching out regarding ${context}. Given our goals, I wanted to ensure we stay aligned on this priority.\n\nPlease let me know if you have any questions or if we should schedule a brief sync.\n\nBest regards,\n[Your Name]`;
    }

    function summarizeNotes() {
      const input = document.getElementById('notes-input').value;
      
      if (!input.trim()) {
        alert('Please enter meeting notes to summarize.');
        return;
      }

      document.getElementById('notes-output-summary').value = "The team reviewed recent progress, highlighted key bottlenecks, and established timeline expectations for upcoming deliverables.";
      document.getElementById('notes-output-actions').value = `1. [Owner] Finalize initial project specification draft.\n2. [Design] Share updated interface mockups for review.\n3. [Engineering] Schedule technical discovery session by EOD Thursday.`;
    }

    function generatePlan() {
      const goal = document.getElementById('planner-input').value;
      const container = document.getElementById('planner-tasks');

      if (!goal.trim()) {
        alert('Please enter a goal.');
        return;
      }

      const tasks = [
        { title: `Define requirements for: ${goal}`, phase: "Phase 1: Planning", priority: "High" },
        { title: "Assign team roles and setup tracking board", phase: "Phase 1: Setup", priority: "Medium" },
        { title: "Execute core implementation deliverables", phase: "Phase 2: Execution", priority: "High" },
        { title: "Conduct QA, testing, and stakeholder review", phase: "Phase 3: Testing", priority: "Medium" },
        { title: "Final deployment and status wrap-up reporting", phase: "Phase 4: Launch", priority: "Low" }
      ];

      container.innerHTML = '';
      tasks.forEach((task, index) => {
        const item = document.createElement('div');
        item.className = 'flex items-center justify-between p-3.5 bg-slate-50 border border-slate-200 rounded-xl hover:bg-white transition-colors';
        item.innerHTML = `
          <div class="flex items-center space-x-3 flex-1 mr-4">
            <input type="checkbox" class="w-4 h-4 text-emerald-600 rounded border-slate-300 focus:ring-emerald-500">
            <input type="text" value="${task.title}" class="font-medium text-slate-800 text-sm bg-transparent border-b border-transparent hover:border-slate-300 focus:border-indigo-500 focus:outline-none w-full">
          </div>
          <div class="flex items-center space-x-2 shrink-0">
            <span class="text-xs text-slate-500 bg-slate-200 px-2 py-1 rounded-md hidden sm:inline-block">${task.phase}</span>
            <span class="text-xs font-semibold px-2.5 py-1 rounded-full ${task.priority === 'High' ? 'bg-red-100 text-red-700' : task.priority === 'Medium' ? 'bg-amber-100 text-amber-700' : 'bg-slate-100 text-slate-700'}">${task.priority}</span>
          </div>
        `;
        container.appendChild(item);
      });

      document.getElementById('task-count').innerText = `${tasks.length} Tasks Generated`;
    }

    // Helper functions
    function copyToClipboard(id) {
      const element = document.getElementById(id);
      element.select();
      navigator.clipboard.writeText(element.value);
      alert('Copied to clipboard!');
    }
  </script>
</body>
</html>
