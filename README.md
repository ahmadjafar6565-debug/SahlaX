# SahlaX
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SahlaX | Unified Financing Execution</title>
    <style>
        /* --- 1. BRAND VARIABLES --- */
        :root {
            --brand-navy: #1B1F3B;    
            --brand-teal: #00B8A9;    
            --brand-teal-dark: #008f83;
            
            /* Glass Theme */
            --bg-base: #f8fafc;
            --glass-bg: rgba(255, 255, 255, 0.85);
            --glass-border: 1px solid rgba(255, 255, 255, 0.8);
            --glass-shadow: 0 15px 35px rgba(0,0,0,0.05);
            --glass-blur: blur(25px);
            
            --text-main: #334155;
            --text-muted: #64748B;
            --border-light: #e2e8f0;

            /* Status Colors */
            --status-review: #f59e0b; /* Amber */
            --status-approved: #10b981; /* Emerald */
            --status-rejected: #ef4444; /* Red */
            --status-pending: #3b82f6; /* Blue */
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; scroll-behavior: smooth; }
        
        body { 
            background-color: var(--bg-base); 
            color: var(--text-main); 
            line-height: 1.6; 
            overflow-x: hidden; 
            position: relative; 
        }

        /* --- 2. ADVANCED ANIMATION CANVAS --- */
        #neural-canvas {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            z-index: -1;
            background: radial-gradient(circle at 50% 50%, #fdfbfb 0%, #ebedee 100%);
        }

        /* --- 3. UTILITY CLASSES --- */
        .container { max-width: 1200px; margin: 0 auto; padding: 0 24px; position: relative; z-index: 2; }
        .text-center { text-align: center; }
        .section-padding { padding: 120px 0; }
        
        a { text-decoration: none; color: inherit; transition: 0.3s; cursor: pointer; }
        ul { list-style: none; }

        /* Buttons */
        .btn {
            display: inline-block; padding: 14px 32px; font-weight: 700;
            border-radius: 50px; transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
            cursor: pointer; letter-spacing: 0.5px; font-size: 16px; border: none;
        }
        .btn-primary {
            background: linear-gradient(135deg, var(--brand-teal) 0%, #009688 100%);
            color: white; box-shadow: 0 10px 25px rgba(0, 184, 169, 0.3);
        }
        .btn-primary:hover { transform: translateY(-3px) scale(1.02); box-shadow: 0 15px 35px rgba(0, 184, 169, 0.45); }

        h1, h2, h3, h4 { color: var(--brand-navy); font-weight: 800; line-height: 1.15; letter-spacing: -0.5px; }
        p { color: var(--text-muted); font-size: 17px; }

        /* --- 4. NAVBAR --- */
        .navbar {
            position: sticky; top: 0; z-index: 1000;
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.5); padding: 20px 0;
        }
        .nav-wrapper { display: flex; justify-content: space-between; align-items: center; }
        .logo-box img { height: 50px; width: auto; display: block; }
        .logo-text { font-size: 32px; font-weight: 800; color: var(--brand-navy); display: none; }
        .logo-text span { color: var(--brand-teal); }
        .nav-links { display: flex; gap: 50px; }
        .nav-links a { font-weight: 700; font-size: 17px; color: var(--brand-navy); position: relative; }
        .nav-links a:hover { color: var(--brand-teal); }
        .nav-links a::after { content: ''; position: absolute; width: 0; height: 3px; bottom: -5px; left: 0; background: var(--brand-teal); transition: 0.3s; }
        .nav-links a:hover::after { width: 100%; }

        /* --- 5. HERO SECTION --- */
        .hero { position: relative; padding: 200px 0 160px; }
        .hero-content { max-width: 1000px; margin: 0 auto; text-align: center; position: relative; z-index: 2; }
        .hero h1 {
            font-size: 68px; margin-bottom: 40px; color: var(--brand-navy);
            background: linear-gradient(135deg, var(--brand-navy) 0%, #34495E 100%);
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
            text-shadow: 0 20px 40px rgba(0,0,0,0.05);
        }
        .hero p { font-size: 24px; max-width: 900px; margin: 0 auto; line-height: 1.5; color: var(--text-muted); font-weight: 500; }

        /* --- 6. CARDS & GRIDS --- */
        .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(350px, 1fr)); gap: 30px; }
        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; }
        @media(max-width: 900px) { .grid-2 { grid-template-columns: 1fr; } }
        
        .feature-card {
            background: rgba(255, 255, 255, 0.5); backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 255, 255, 0.6); padding: 45px; border-radius: 24px;
            transition: 0.3s; box-shadow: 0 4px 20px rgba(0,0,0,0.02); cursor: pointer;
            position: relative; overflow: hidden; height: 100%;
        }
        .feature-card.compact { padding: 30px; border-radius: 20px; }
        .feature-card.compact h4 { margin-bottom: 10px; font-size: 18px; }
        .feature-card.compact p { font-size: 15px; }
        .feature-card:hover { transform: translateY(-8px); background: rgba(255, 255, 255, 0.95); box-shadow: 0 20px 40px rgba(0, 184, 169, 0.15); border-color: var(--brand-teal); }
        .feature-card::after { content: 'View Details →'; position: absolute; bottom: 20px; right: 20px; font-size: 13px; font-weight: 700; color: var(--brand-teal); opacity: 0; transition: 0.3s; transform: translateX(-10px); }
        .feature-card:hover::after { opacity: 1; transform: translateX(0); }

        .icon-box {
            width: 64px; height: 64px; background: white; color: var(--brand-teal);
            border-radius: 18px; display: flex; align-items: center; justify-content: center;
            font-size: 28px; margin-bottom: 25px; box-shadow: 0 10px 20px rgba(0,0,0,0.05);
        }
        .feature-card h3, .feature-card h4 { font-size: 20px; margin-bottom: 12px; color: var(--brand-navy); font-weight: 800; }
        .feature-card p { font-size: 16px; color: var(--text-muted); line-height: 1.6; }

        /* --- 7. LEADERSHIP (FIXED SCROLL) --- */
        /* Added scroll-margin-top so the sticky header doesn't cover the title when clicked */
        #leadership { scroll-margin-top: 130px; }

        .leadership-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 30px; margin-top: 50px; }
        .leader-card-small {
            background: rgba(255, 255, 255, 0.7); backdrop-filter: blur(10px);
            padding: 40px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.04); 
            border: 1px solid rgba(255,255,255,0.8); text-align: left; transition: 0.3s;
        }
        .leader-card-small:hover { transform: translateY(-3px); box-shadow: 0 15px 35px rgba(0,0,0,0.08); }
        .leader-role { font-size: 18px; text-transform: uppercase; letter-spacing: 0.5px; color: var(--brand-teal); font-weight: 800; margin-bottom: 8px; }
        .leader-name { font-size: 14px; font-weight: 600; color: var(--text-muted); }

        /* --- 8. MODALS & FORMS --- */
        /* FIX: Increased z-index to 6000 so it sits ABOVE the dashboard (z-index 5000) */
        .modal-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(27, 31, 59, 0.6); backdrop-filter: blur(12px);
            z-index: 6000; 
            display: none; align-items: center; justify-content: center;
        }
        .modal-card {
            background: #ffffff; padding: 50px; border-radius: 24px;
            width: 95%; max-width: 600px; text-align: left;
            box-shadow: 0 40px 80px rgba(0,0,0,0.4); position: relative;
            animation: slideUp 0.3s cubic-bezier(0.165, 0.84, 0.44, 1);
            max-height: 90vh; overflow-y: auto;
        }
        .modal-card.modal-lg { max-width: 1000px; padding: 50px; }

        @keyframes slideUp { from { transform: translateY(40px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
        
        .modal-close { position: absolute; top: 30px; right: 30px; font-size: 28px; cursor: pointer; color: var(--text-muted); transition: 0.2s;}
        .modal-close:hover { color: var(--brand-navy); transform: rotate(90deg); }

        #modal-title { color: var(--brand-navy); margin-bottom: 25px; font-size: 30px; line-height: 1.2; border-bottom: 2px solid var(--brand-teal); padding-bottom: 15px; display: inline-block;}
        #modal-body h3 { color: var(--brand-navy); margin-top: 30px; margin-bottom: 15px; font-size: 20px; font-weight: 700;}
        #modal-body p { font-size: 16px; color: var(--text-main); margin-bottom: 15px; line-height: 1.7; }
        #modal-body ul { padding-left: 20px; margin-bottom: 15px; }
        #modal-body li { margin-bottom: 10px; color: var(--text-muted); list-style: disc; }

        /* Auth/Form Styles */
        .form-grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .form-grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 20px; }
        @media(max-width: 700px) { .form-grid-2, .form-grid-3 { grid-template-columns: 1fr; } }

        .form-group { margin-bottom: 20px; }
        .form-label { display: block; font-size: 14px; font-weight: 600; margin-bottom: 8px; color: var(--brand-navy); }
        .form-input { 
            width: 100%; padding: 14px; border: 1px solid #e2e8f0; border-radius: 10px; 
            font-size: 15px; transition: 0.3s; background: #f8fafc;
        }
        .form-input:focus { outline: none; border-color: var(--brand-teal); background: white; box-shadow: 0 0 0 4px rgba(0, 184, 169, 0.1); }
        .form-hint { font-size: 12px; color: #94a3b8; margin-top: 5px; }

        .checkbox-group { display: flex; align-items: flex-start; gap: 10px; margin-bottom: 15px; }
        .checkbox-input { width: 18px; height: 18px; margin-top: 3px; accent-color: var(--brand-teal); }
        .checkbox-label { font-size: 14px; color: var(--text-main); }

        .modal-btn { display: block; width: 100%; padding: 16px; margin-bottom: 15px; border-radius: 12px; font-weight: 700; font-size: 16px; transition: 0.2s; cursor: pointer; text-align: center; }
        .modal-btn-login { background: var(--brand-navy); color: white; border: none; box-shadow: 0 8px 20px rgba(27, 31, 59, 0.25); }
        .modal-btn-login:hover { background: #2c3e50; transform: translateY(-2px); }
        .modal-btn-outline { background: white; color: var(--brand-navy); border: 2px solid #e2e8f0; }
        .modal-btn-outline:hover { background: #f8fafc; border-color: var(--brand-navy); }
        .modal-btn-teal { background: var(--brand-teal); color: white; border: none; }
        .modal-btn-teal:hover { background: var(--brand-teal-dark); }

        .auth-toggle { display: flex; background: #f1f5f9; padding: 5px; border-radius: 12px; margin-bottom: 30px; }
        .toggle-btn { flex: 1; padding: 10px; text-align: center; border-radius: 8px; cursor: pointer; font-weight: 600; font-size: 14px; color: var(--text-muted); transition: 0.3s; }
        .toggle-btn.active { background: white; color: var(--brand-navy); box-shadow: 0 2px 5px rgba(0,0,0,0.05); }

        .wizard-progress { display: flex; justify-content: space-between; margin-bottom: 40px; position: relative; max-width: 600px; margin-left: auto; margin-right: auto;}
        .wizard-progress::before { content: ''; position: absolute; top: 15px; left: 0; width: 100%; height: 2px; background: #e2e8f0; z-index: 0; }
        .step-dot { width: 32px; height: 32px; background: #e2e8f0; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; color: #64748b; position: relative; z-index: 1; transition: 0.3s; }
        .step-dot.active { background: var(--brand-teal); color: white; transform: scale(1.1); box-shadow: 0 0 0 4px rgba(0,184,169,0.2);}
        .step-dot.completed { background: var(--brand-navy); color: white; }
        .step-label { position: absolute; top: 40px; font-size: 12px; color: #94a3b8; width: 100px; text-align: center; left: 50%; transform: translateX(-50%); font-weight: 600;}
        .step-dot.active + .step-label { color: var(--brand-teal); }

        .file-box { border: 2px dashed #cbd5e1; border-radius: 12px; padding: 25px; text-align: center; cursor: pointer; transition: 0.3s; background: #f8fafc; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 120px;}
        .file-box:hover { border-color: var(--brand-teal); background: #f0fdfc; }
        .file-icon { font-size: 32px; margin-bottom: 10px; display: block; color: var(--brand-teal);}
        .file-desc { font-size: 13px; font-weight: 600; color: var(--brand-navy); }
        .file-sub { font-size: 11px; color: #94a3b8; }

        .section-header { border-bottom: 1px solid #e2e8f0; padding-bottom: 15px; margin-bottom: 25px; display: flex; align-items: center; justify-content: space-between; }
        .section-header h4 { font-size: 18px; color: var(--brand-navy); margin: 0; }
        .section-header span { font-size: 13px; color: #94a3b8; font-weight: 600; background: #f1f5f9; padding: 4px 10px; border-radius: 20px;}

        /* --- NEW DASHBOARD INTERFACE (Full Overlay) --- */
        #dashboard-container {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: #f1f5f9; z-index: 5000; display: flex;
            transition: 0.3s;
        }
        
        /* Sidebar */
        .dash-sidebar {
            width: 260px; background: var(--brand-navy); color: white;
            display: flex; flex-direction: column; padding: 30px 20px;
        }
        .dash-logo { font-size: 24px; font-weight: 800; margin-bottom: 50px; padding-left: 10px; }
        .dash-logo span { color: var(--brand-teal); }
        .nav-item { 
            padding: 15px; margin-bottom: 10px; border-radius: 12px; cursor: pointer; 
            color: #94a3b8; font-weight: 600; display: flex; align-items: center; gap: 15px; transition: 0.2s;
        }
        .nav-item:hover, .nav-item.active { background: rgba(255,255,255,0.1); color: white; }
        .nav-icon { font-size: 18px; }

        /* Main Content */
        .dash-main { flex: 1; padding: 30px 40px; overflow-y: auto; }
        .dash-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 40px; }
        .user-profile { display: flex; align-items: center; gap: 15px; }
        .avatar { width: 45px; height: 45px; background: #e2e8f0; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; color: var(--brand-navy); }

        /* Metrics */
        .metrics-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 25px; margin-bottom: 40px; }
        .metric-card { background: white; padding: 25px; border-radius: 16px; box-shadow: 0 4px 20px rgba(0,0,0,0.03); border: 1px solid var(--border-light); }
        .metric-label { font-size: 14px; color: var(--text-muted); margin-bottom: 10px; text-transform: uppercase; letter-spacing: 0.5px; }
        .metric-value { font-size: 32px; font-weight: 800; color: var(--brand-navy); }
        .metric-sub { font-size: 13px; color: var(--brand-teal); margin-top: 5px; display: block; }

        /* Pipeline Table */
        .pipeline-section { background: white; border-radius: 16px; box-shadow: 0 4px 20px rgba(0,0,0,0.03); overflow: hidden; padding: 25px; }
        .table-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
        .btn-apply { background: var(--brand-navy); color: white; padding: 12px 25px; border-radius: 10px; border: none; font-weight: 600; cursor: pointer; display: flex; align-items: center; gap: 10px; box-shadow: 0 5px 15px rgba(27, 31, 59, 0.2); transition: 0.2s;}
        .btn-apply:hover { background: #2c3e50; transform: translateY(-2px); }

        .pipeline-table { width: 100%; border-collapse: collapse; }
        .pipeline-table th { background: #f8fafc; padding: 15px; text-align: left; font-size: 13px; color: var(--text-muted); font-weight: 600; text-transform: uppercase; }
        .pipeline-table td { padding: 20px 15px; border-bottom: 1px solid var(--border-light); font-size: 15px; color: var(--text-main); }
        .pipeline-table tr:hover { background: #fdfdfd; }
        
        .status-badge { padding: 6px 12px; border-radius: 20px; font-size: 12px; font-weight: 700; display: inline-block; }
        .st-review { background: #fff7ed; color: #c2410c; } /* Amber */
        .st-diligence { background: #eff6ff; color: #1d4ed8; } /* Blue */
        .st-approved { background: #ecfdf5; color: #047857; } /* Green */

        /* --- BANK LIST MODAL --- */
        .bank-search-bar { width: 100%; padding: 15px; border-radius: 12px; border: 1px solid #cbd5e1; margin-bottom: 25px; font-size: 16px; background: #fff url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="%2394a3b8" viewBox="0 0 16 16"><path d="M11.742 10.344a6.5 6.5 0 1 0-1.397 1.398h-.001c.03.04.062.078.098.115l3.85 3.85a1 1 0 0 0 1.415-1.414l-3.85-3.85a1.007 1.007 0 0 0-.115-.1zM12 6.5a5.5 5.5 0 1 1-11 0 5.5 5.5 0 0 1 11 0z"/></svg>') no-repeat 95% center; }
        .bank-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(130px, 1fr)); gap: 15px; max-height: 500px; overflow-y: auto; padding: 5px; }
        .bank-card { 
            background: #fff; border: 1px solid #e2e8f0; border-radius: 12px; padding: 20px 10px; 
            text-align: center; cursor: pointer; transition: 0.2s; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 140px;
        }
        .bank-card:hover { border-color: var(--brand-teal); box-shadow: 0 5px 15px rgba(0,184,169,0.15); transform: translateY(-3px); }
        .bank-logo { width: 50px; height: 50px; background: #f1f5f9; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 800; color: var(--brand-navy); margin-bottom: 10px; font-size: 14px; overflow: hidden; white-space: nowrap;}
        .bank-name { font-size: 13px; font-weight: 700; color: var(--text-main); line-height: 1.3; }

        /* --- CP FORM STYLES --- */
        .cp-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 2px solid var(--brand-teal); padding-bottom: 15px; margin-bottom: 25px; }
        .form-section { background: #f8fafc; padding: 20px; border-radius: 12px; border: 1px solid #e2e8f0; margin-bottom: 20px; }
        .form-section h5 { color: var(--brand-teal); margin-bottom: 15px; font-size: 15px; text-transform: uppercase; letter-spacing: 0.5px; border-bottom: 1px solid #e2e8f0; padding-bottom: 10px;}

        /* --- TRACKER STYLES --- */
        .tracker-steps { display: flex; justify-content: space-between; position: relative; margin-top: 40px; }
        .tracker-steps::before { content: ''; position: absolute; top: 15px; left: 0; width: 100%; height: 3px; background: #e2e8f0; z-index: 0; }
        .t-step { position: relative; z-index: 1; text-align: center; width: 20%; }
        .t-dot { width: 35px; height: 35px; background: white; border: 3px solid #e2e8f0; border-radius: 50%; margin: 0 auto 10px; display: flex; align-items: center; justify-content: center; font-weight: bold; color: #cbd5e1; transition: 0.3s; }
        .t-label { font-size: 11px; font-weight: 600; color: var(--text-muted); transition: 0.3s; }
        
        .t-step.active .t-dot { border-color: var(--brand-teal); background: var(--brand-teal); color: white; transform: scale(1.1); }
        .t-step.active .t-label { color: var(--brand-navy); }
        .t-step.completed .t-dot { border-color: var(--brand-navy); background: var(--brand-navy); color: white; }

        /* --- 9. FOOTER --- */
        footer { background-color: var(--brand-navy); color: white; padding: 100px 0 30px; position: relative; z-index: 2; }
        .footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr; gap: 40px; padding-bottom: 50px; border-bottom: 1px solid rgba(255,255,255,0.1); }
        .footer-col h4 { color: white; margin-bottom: 25px; font-size: 14px; text-transform: uppercase; letter-spacing: 1px; }
        .footer-col a { color: #94a3b8; font-size: 15px; }
        .footer-col a:hover { color: var(--brand-teal); }
        .copyright { text-align: center; color: #64748b; margin-top: 40px; font-size: 13px; }

        /* Helper */
        .hidden { display: none !important; }

        /* View Placeholders */
        .view-placeholder { padding: 40px; text-align: center; background: white; border-radius: 16px; border: 2px dashed #e2e8f0; margin-top: 20px;}
        .view-placeholder h3 { margin-bottom: 10px; font-size: 24px;}
        .view-placeholder p { color: #94a3b8; }

        /* ==============================================
           MOBILE RESPONSIVENESS FIXES
           This block ensures things stack correctly on
           phones instead of mixing/overlapping.
           ==============================================
        */
        @media (max-width: 900px) {
            /* 1. Fix Navbar Overlapping */
            .nav-wrapper { flex-direction: column; gap: 20px; }
            .nav-links { gap: 15px; flex-wrap: wrap; justify-content: center; margin-bottom: 10px; }
            
            /* 2. Fix Grid Sizing (Stack columns vertically) */
            .grid-3 { grid-template-columns: 1fr; }
            
            /* 3. Fix Dashboard Layout (Sidebar squishing content) */
            #dashboard-container { flex-direction: column; }
            /* Turn sidebar into a top scrollable bar on mobile */
            .dash-sidebar { width: 100%; height: auto; flex-direction: row; overflow-x: auto; padding: 15px; gap: 15px; align-items: center; white-space: nowrap; }
            .dash-logo { margin-bottom: 0; margin-right: 20px; font-size: 20px; }
            .nav-item { margin-bottom: 0; padding: 8px 12px; font-size: 14px; }
            .dash-main { padding: 20px; }
            
            /* 4. Fix Metrics Grid in Dashboard */
            .metrics-grid { grid-template-columns: 1fr; }
            
            /* 5. Fix Hero Text Sizing */
            .hero h1 { font-size: 40px; }
            .hero p { font-size: 18px; }
            
            /* 6. Fix Modal Sizing */
            .modal-card { padding: 25px; width: 90%; margin: 10px auto; max-height: 85vh; }
            
            /* 7. Allow Tables to Scroll Horizontally */
            .pipeline-section { overflow-x: auto; }
            .pipeline-table { min-width: 600px; } 

            /* 8. Fix footer stacking */
            .footer-grid { grid-template-columns: 1fr; gap: 30px; text-align: center;}
        }

    </style>
</head>
<body>

    <div id="landing-container">
        <canvas id="neural-canvas"></canvas>

        <nav class="navbar">
            <div class="container nav-wrapper">
                <div class="logo-box">
                    <img src="Logo.jpg" alt="SahlaX Logo" onerror="this.style.display='none'; document.querySelector('.logo-text').style.display='block';">
                    <div class="logo-text">Sahla<span>X</span></div>
                </div>
                <ul class="nav-links">
                    <li><a href="#platform">Platform</a></li>
                    <li><a href="#solutions">Solutions</a></li>
                    <li><a href="#leadership">Leadership</a></li>
                    <li><a href="#about">About</a></li>
                </ul>
                <button class="btn btn-primary" onclick="openAuthModal()">Get Started</button>
            </div>
        </nav>

        <section class="hero">
            <div class="hero-content">
                <h1>A Centralized Digital Platform for Financing Operations</h1>
                <p>Streamlining business financing with real-time visibility and seamless execution</p>
            </div>
        </section>

        <section class="section-padding" id="solutions">
            <div class="container">
                <div class="text-center" style="margin-bottom: 60px;">
                    <h2 style="font-size: 48px;">The Digital Financing Execution with SahlaX</h2>
                </div>
                <div class="text-center" style="margin-bottom: 40px;">
                    <h3 style="color: var(--brand-teal); font-size: 28px; margin-bottom: 10px;">Why SahlaX?</h3>
                    <p>Digital, transparent, and compliant business financing execution</p>
                </div>
                <div class="grid-2">
                    <div class="feature-card compact" onclick="openDetailModal('origination')"><h4>Digital Credit Proposal Origination and Transaction Execution</h4><p>Standardized creation, submission, and execution protocols.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('docs')"><h4>Centralized Digital Documentation</h4><p>Secure digital repository with audit-grade version control.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('visibility')"><h4>Real-Time Credit Proposal and Transaction Visibility</h4><p>Live monitoring of liquidity limits, proposals, and pending actions.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('shariah')"><h4>Controlled Execution Sequencing</h4><p>Automated execution sequence that cannot be bypassed.</p></div>
                </div>
            </div>
        </section>

        <section class="section-padding" id="platform">
            <div class="container">
                <div class="text-center" style="margin-bottom: 70px;">
                    <h2 style="font-size: 42px;">Institutional Execution Capabilities</h2>
                </div>
                <div class="grid-3">
                    <div class="feature-card" onclick="openDetailModal('protocol')"><div class="icon-box">📄</div><h3>Credit Proposal & Approval Management</h3><p>Standardized credit proposal forms with formal clarification cycles and version control.</p></div>
                    <div class="feature-card" onclick="openDetailModal('execution')"><div class="icon-box">⚙️</div><h3>Credit Facility Execution & Monitoring</h3><p>Converts credit sanctioning into structured execution workflows with mandatory checkpoints.</p></div>
                    <div class="feature-card" onclick="openDetailModal('governance')"><div class="icon-box">☪️</div><h3>Shariah Compliance Management</h3><p>Technically enforced sequencing with mandatory evidence uploads aligned with AAOIFI standards.</p></div>
                    <div class="feature-card" onclick="openDetailModal('audit')"><div class="icon-box">🔐</div><h3>Regulatory & Audit Documentation Repository</h3><p>Centralized evidence vault with transaction-linked tagging and immutable audit logs.</p></div>
                    <div class="feature-card" onclick="openDetailModal('liquidity')"><div class="icon-box">📊</div><h3>Credit Limits & Utilization Tracking</h3><p>Unified view of total sanctioned limits, utilized amounts, and pending actions.</p></div>
                    <div class="feature-card" onclick="openDetailModal('rbac')"><div class="icon-box">🛡</div><h3>User Roles & Access Controls</h3><p>Strict segregation of duties (Maker, Checker, Approver) with digital signatures.</p></div>
                </div>
            </div>
        </section>

        <section class="section-padding" id="about">
            <div class="container">
                <div class="text-center" style="margin-bottom: 60px; max-width: 800px; margin-left: auto; margin-right: auto;">
                    <h2 style="font-size: 42px;">About SahlaX</h2>
                    <p style="margin-top: 20px;">SahlaX provides the digital infrastructure to standardize the credit proposal and execution layer of financing.</p>
                </div>
                
                <div id="leadership" class="text-center" style="margin-top: 40px; margin-bottom: 20px;">
                     <h3 style="color: var(--brand-navy); font-size: 28px;">Leadership</h3>
                </div>
                <div class="leadership-grid">
                    <div class="leader-card-small" onclick="openDetailModal('ceo')" style="cursor: pointer;"><div class="leader-role">President & CEO</div><div class="leader-name">Ahmad Jafar</div></div>
                    <div class="leader-card-small"><div class="leader-role">Chief Operating Officer</div><div class="leader-name">To Be Decided</div></div>
                    <div class="leader-card-small"><div class="leader-role">Chief Technology Officer</div><div class="leader-name">To Be Decided</div></div>
                </div>
            </div>
        </section>

        <footer>
            <div class="container">
                <div class="footer-grid">
                    <div class="footer-col"><h2 style="color: white; margin-bottom: 20px;">Sahla<span style="color: var(--brand-teal);">X</span></h2><p style="color: #94a3b8; font-size: 14px;">A Centralized Digital Platform for Financing Operations</p></div>
                    <div class="footer-col"><h4>Platform</h4><ul><li><a href="#platform">Platform</a></li><li><a href="#solutions">Solutions</a></li><li><a href="#about">About</a></li></ul></div>
                    <div class="footer-col"><h4>Legal & Governance</h4><ul><li><a onclick="openDetailModal('privacy')">Privacy Policy</a></li><li><a onclick="openDetailModal('terms')">Terms of Use</a></li><li><a onclick="openDetailModal('gov_frame')">Governance Framework</a></li></ul></div>
                </div>
                <div class="copyright">&copy; 2026 SahlaX Financial Systems. All rights reserved.</div>
            </div>
        </footer>
    </div>

    <div id="dashboard-container" class="hidden">
        
        <div class="dash-sidebar">
            <div class="dash-logo">Sahla<span>X</span></div>
            <div class="nav-item active" onclick="switchView('dashboard', this)"><span class="nav-icon">📊</span> Dashboard</div>
            <div class="nav-item" onclick="switchView('applications', this)"><span class="nav-icon">📄</span> Applications</div>
            <div class="nav-item" onclick="switchView('facilities', this)"><span class="nav-icon">💼</span> Active Facilities</div>
            <div class="nav-item" onclick="switchView('shariah', this)"><span class="nav-icon">⚖️</span> Shariah Compliance</div>
            <div class="nav-item" onclick="switchView('documents', this)"><span class="nav-icon">📂</span> Documents</div>
            <div style="flex:1"></div>
            <div class="nav-item" onclick="logout()"><span class="nav-icon">🚪</span> Logout</div>
        </div>

        <div class="dash-main">
            <div class="dash-header">
                <div>
                    <h2 style="color: var(--brand-navy);">Welcome, Engro Corporation Limited</h2>
                    <p style="color: var(--text-muted); font-size: 14px;">NTN: 0712163-7 | Status: Active | Verisys Verified</p>
                </div>
                <div class="user-profile">
                    <div style="text-align: right;">
                        <div style="font-weight: 700; font-size: 14px;">Mr. Ali Khan</div>
                        <div style="font-size: 12px; color: var(--text-muted);">Chief Financial Officer</div>
                    </div>
                    <div class="avatar">AK</div>
                </div>
            </div>

            <div id="view-dashboard">
                <div class="metrics-grid">
                    <div class="metric-card">
                        <div class="metric-label">Total Approved Limits</div>
                        <div class="metric-value">PKR 850M</div>
                        <span class="metric-sub">Across 4 Banking Partners</span>
                    </div>
                    <div class="metric-card">
                        <div class="metric-label">Current Utilization</div>
                        <div class="metric-value" style="color: #f59e0b;">PKR 320M</div>
                        <span class="metric-sub">37.6% Utilized</span>
                    </div>
                    <div class="metric-card">
                        <div class="metric-label">Pending Applications</div>
                        <div class="metric-value" style="color: var(--brand-teal);">2 Requests</div>
                        <span class="metric-sub">1 in Due Diligence, 1 in RM Review</span>
                    </div>
                </div>

                <div class="pipeline-section">
                    <div class="table-header">
                        <h3 style="color: var(--brand-navy); margin:0;">Financing Pipeline</h3>
                        <button class="btn-apply" onclick="openBankMarketplace()">
                            Apply for Financing
                        </button>
                    </div>

                    <table class="pipeline-table">
                        <thead>
                            <tr>
                                <th>Bank</th>
                                <th>Facility Type</th>
                                <th>Amount (PKR)</th>
                                <th>Date Applied</th>
                                <th>Current Status</th>
                                <th>Action</th>
                            </tr>
                        </thead>
                        <tbody id="pipeline-body">
                            <tr>
                                <td style="font-weight: 600;">Meezan Bank</td>
                                <td>Running Musharakah</td>
                                <td>150,000,000</td>
                                <td>Jan 05, 2026</td>
                                <td><span class="status-badge st-diligence">Detailed Due Diligence</span></td>
                                <td><a href="#" style="color:var(--brand-teal); font-size:13px; font-weight:600;">View Details</a></td>
                            </tr>
                            <tr>
                                <td style="font-weight: 600;">HBL</td>
                                <td>LC (Murabaha)</td>
                                <td>50,000,000</td>
                                <td>Jan 10, 2026</td>
                                <td><span class="status-badge st-review">RM Initial Review</span></td>
                                <td><a href="#" style="color:var(--brand-teal); font-size:13px; font-weight:600;">View Details</a></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <div id="view-applications" class="hidden">
                 <div class="section-header"><h4>Submitted Applications</h4></div>
                 <div class="view-placeholder">
                     <span style="font-size:40px;">📄</span>
                     <h3>Application Archive</h3>
                     <p>View history of all submitted CPs and their final outcomes.</p>
                     <button class="btn btn-primary" style="margin-top:15px;" onclick="switchView('dashboard', document.querySelector('.nav-item.active'))">View Pipeline</button>
                 </div>
            </div>

            <div id="view-facilities" class="hidden">
                <div class="section-header"><h4>Active Credit Lines</h4></div>
                 <div class="pipeline-section">
                     <table class="pipeline-table">
                         <thead>
                             <tr><th>Bank</th><th>Line Type</th><th>Limit</th><th>Utilized</th><th>Expiry</th></tr>
                         </thead>
                         <tbody>
                             <tr><td style="font-weight:600">Standard Chartered</td><td>Running Musharakah</td><td>300M</td><td>100M</td><td>Dec 2026</td></tr>
                             <tr><td style="font-weight:600">Meezan Bank</td><td>Ijarah</td><td>250M</td><td>220M</td><td>Jun 2027</td></tr>
                             <tr><td style="font-weight:600">Faysal Bank</td><td>IERS (Part II)</td><td>300M</td><td>0</td><td>Dec 2026</td></tr>
                         </tbody>
                     </table>
                 </div>
            </div>

            <div id="view-shariah" class="hidden">
                <div class="section-header"><h4>Comprehensive Islamic Financing Facilities (SBP Approved)</h4></div>
                <div class="grid-3">
                    <div class="feature-card compact" onclick="openDetailModal('sh_murabaha')"><h4 style="color: var(--brand-teal);">Murabaha</h4><p>Cost-plus financing for raw material & inventory procurement.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_musawamah')"><h4 style="color: var(--brand-teal);">Musawamah</h4><p>Trading-based financing without disclosure of cost price.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_ijarah')"><h4 style="color: var(--brand-teal);">Ijarah</h4><p>Leasing arrangement for plant, machinery & vehicles.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_running_musharakah')"><h4 style="color: var(--brand-teal);">Running Musharakah</h4><p>Shirkat-ul-Aqd based working capital financing.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_diminishing_musharakah')"><h4 style="color: var(--brand-teal);">Diminishing Musharakah</h4><p>Joint ownership structure for long-term asset financing.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_istisna')"><h4 style="color: var(--brand-teal);">Istisna</h4><p>Manufacturing contract for future delivery of goods (Project/Export).</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_salam')"><h4 style="color: var(--brand-teal);">Salam</h4><p>Advance payment for goods to be delivered later (Agri/Commodity).</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_tijarah')"><h4 style="color: var(--brand-teal);">Tijarah</h4><p>Finished goods financing for liquidity generation.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_wakalah')"><h4 style="color: var(--brand-teal);">Wakalah (Istithmar)</h4><p>Agency-based investment often used for LCs & Import Financing.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_kafalah')"><h4 style="color: var(--brand-teal);">Kafalah</h4><p>Islamic Bank Guarantees and performance bonds.</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_mudarabah')"><h4 style="color: var(--brand-teal);">Mudarabah</h4><p>Profit-sharing investment management (Bank as Rabb-ul-Maal).</p></div>
                    <div class="feature-card compact" onclick="openDetailModal('sh_tawarruq')"><h4 style="color: var(--brand-teal);">Tawarruq (Commodity Murabaha)</h4><p>Monetization for immediate liquidity via commodity trading.</p></div>
                </div>
            </div>

            <div id="view-documents" class="hidden">
                <div class="section-header"><h4>Corporate Documentation Vault</h4></div>
                <div class="grid-3">
                    <div class="file-box"><span class="file-icon">📁</span><span style="font-weight:600; color:#334155">Legal Docs</span></div>
                    <div class="file-box"><span class="file-icon">📁</span><span style="font-weight:600; color:#334155">Audited Fin.</span></div>
                    <div class="file-box"><span class="file-icon">📁</span><span style="font-weight:600; color:#334155">Board Res.</span></div>
                </div>
            </div>

        </div>
    </div>

    <div class="modal-overlay" id="bank-modal">
        <div class="modal-card modal-lg">
            <span class="modal-close" onclick="closeBankModal()">&times;</span>
            <div class="section-header">
                <h4>Select Financing Partner</h4>
                <span>All Scheduled Banks (Pakistan)</span>
            </div>
            <input type="text" class="bank-search-bar" placeholder="Search Bank (e.g. HBL, Meezan, Alfalah)..." onkeyup="filterBanks(this.value)">
            <div class="bank-grid" id="bank-list-container">
                </div>
        </div>
    </div>

    <div class="modal-overlay" id="cp-form-modal">
        <div class="modal-card modal-lg">
            <span class="modal-close" onclick="closeCPModal()">&times;</span>
            
            <div class="cp-header">
                <div>
                    <h2 style="color: var(--brand-navy); margin:0;">Credit Application Form</h2>
                    <p style="color: var(--text-muted); font-size:14px; margin-top:5px;">In accordance with SBP Prudential Regulations for Corporate/Commercial Banking</p>
                </div>
                <div style="text-align: right;">
                    <div style="font-size:12px; color: #94a3b8;">Application To:</div>
                    <div id="cp-target-bank" style="font-weight:800; font-size:18px; color: var(--brand-teal);">BANK NAME</div>
                </div>
            </div>

            <div style="height: 60vh; overflow-y: auto; padding-right: 15px;">
                
                <div class="form-section">
                    <h5>1. Borrower Basic Profile (Auto-Filled from KYC)</h5>
                    <div class="form-grid-2">
                        <div class="form-group"><label class="form-label">Company Name</label><input type="text" value="Engro Corporation Limited" readonly class="form-input" style="background:#f1f5f9;"></div>
                        <div class="form-group"><label class="form-label">NTN</label><input type="text" value="0712163-7" readonly class="form-input" style="background:#f1f5f9;"></div>
                    </div>
                    <div class="form-grid-2">
                        <div class="form-group"><label class="form-label">Industry / Sector</label><input type="text" value="Fertilizer & Chemicals" readonly class="form-input" style="background:#f1f5f9;"></div>
                        <div class="form-group"><label class="form-label">Legal Status</label><input type="text" value="Public Listed Company" readonly class="form-input" style="background:#f1f5f9;"></div>
                    </div>
                    <div class="form-group"><label class="form-label">Registered Address</label><input type="text" value="The Harbour Front Building, HC-3, Marine Drive, Block 4, Clifton, Karachi" readonly class="form-input" style="background:#f1f5f9;"></div>
                </div>

                <div class="form-section">
                    <h5>2. Management & Ownership Quality</h5>
                    <div class="form-group">
                        <label class="form-label">Principal/Sponsor Directors (As per Form 29)</label>
                        <textarea class="form-input" rows="2" placeholder="Enter Name and CNIC of Directors holding > 10% shares"></textarea>
                    </div>
                    <div class="form-grid-2">
                        <div class="form-group"><label class="form-label">Chief Executive Officer</label><input type="text" class="form-input"></div>
                        <div class="form-group"><label class="form-label">Key Contact Person</label><input type="text" class="form-input"></div>
                    </div>
                </div>

                <div class="form-section">
                    <h5>3. Islamic Financing Facilities Requested</h5>
                    <div class="form-grid-2">
                        <div class="form-group">
                            <label class="form-label">Nature of Facility (Islamic Modes)</label>
                            <select class="form-input" id="cp-type">
                                <option>Running Musharakah (Working Capital)</option>
                                <option>Diminishing Musharakah (Long Term)</option>
                                <option>Murabaha (Raw Material Procurement)</option>
                                <option>Istisna / Salam (Export/Manufacturing)</option>
                                <option>Ijarah (Vehicle/Plant Lease)</option>
                                <option>Wakalah (Letter of Credit)</option>
                                <option>Kafalah (Bank Guarantee)</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Requested Limit (PKR)</label>
                            <input type="number" id="cp-amount" class="form-input" placeholder="e.g. 100,000,000">
                        </div>
                    </div>
                    <div class="form-grid-3">
                         <div class="form-group"><label class="form-label">Tenor</label><input type="text" class="form-input" placeholder="e.g. 1 Year / 5 Years"></div>
                         <div class="form-group"><label class="form-label">Exp. Pricing (KIBOR+)</label><input type="text" class="form-input" placeholder="e.g. K + 1.5%"></div>
                         <div class="form-group"><label class="form-label">Proposed Expiry</label><input type="date" class="form-input"></div>
                    </div>
                    <div class="form-group"><label class="form-label">Shariah Compliant Purpose of Facility</label><textarea class="form-input" rows="2" placeholder="e.g. To purchase raw material X for production of Y..."></textarea></div>
                </div>

                <div class="form-section">
                    <h5>4. Details of Security / Collateral Offered</h5>
                    <div class="form-group">
                        <label class="form-label">Primary Security</label>
                        <select class="form-input">
                            <option>First Pari Passu Charge on Current Assets</option>
                            <option>Ranking Charge on Current Assets</option>
                            <option>Pledge of Stocks/Goods (Mu'ajjal)</option>
                            <option>Lien on Deposit / Cash Margin</option>
                            <option>Hypothecation of Receivables</option>
                        </select>
                    </div>
                    <div class="form-grid-2">
                         <div class="form-group"><label class="form-label">Collateral Value (PKR)</label><input type="number" class="form-input"></div>
                         <div class="form-group"><label class="form-label">Margin (%)</label><input type="number" class="form-input" placeholder="e.g. 25%"></div>
                    </div>
                    <div class="form-group"><label class="form-label">Secondary Security / Mortgage (Optional)</label><input type="text" class="form-input" placeholder="e.g. Equitable Mortgage on Factory Land measuring..."></div>
                </div>

                <div class="form-section">
                    <h5>5. Key Financial Data (Last Audited)</h5>
                    <div class="form-grid-3">
                        <div class="form-group"><label class="form-label">Total Assets</label><input type="number" class="form-input"></div>
                        <div class="form-group"><label class="form-label">Current Assets</label><input type="number" class="form-input"></div>
                        <div class="form-group"><label class="form-label">Current Liabilities</label><input type="number" class="form-input"></div>
                    </div>
                    <div class="form-grid-3">
                        <div class="form-group"><label class="form-label">Sales / Turnover</label><input type="number" class="form-input"></div>
                        <div class="form-group"><label class="form-label">Net Profit (After Tax)</label><input type="number" class="form-input"></div>
                        <div class="form-group"><label class="form-label">Total Equity</label><input type="number" class="form-input"></div>
                    </div>
                </div>

                <div class="form-section">
                    <h5>6. Trade Volume (Import/Export)</h5>
                    <div class="form-grid-2">
                        <div class="form-group"><label class="form-label">Annual Exports (USD)</label><input type="number" class="form-input"></div>
                        <div class="form-group"><label class="form-label">Annual Imports (USD)</label><input type="number" class="form-input"></div>
                    </div>
                </div>

                <div class="form-section">
                    <h5>7. SBP Prudential Regulations Declarations</h5>
                    <div class="form-group"><label class="form-label">Total Exposure of Group from all Banks (Fund & Non-Fund)</label><input type="number" class="form-input" placeholder="PKR Amount"></div>
                    
                    <div style="background: #fff; padding: 15px; border: 1px solid #e2e8f0; border-radius: 8px;">
                        <div class="checkbox-group"><input type="checkbox" class="checkbox-input"><label class="checkbox-label">We declare that the company is NOT in default with any financial institution (e-CIB clear).</label></div>
                        <div class="checkbox-group"><input type="checkbox" class="checkbox-input"><label class="checkbox-label">We declare that no Write-off / Waiver has been availed in the last 5 years.</label></div>
                        <div class="checkbox-group"><input type="checkbox" class="checkbox-input"><label class="checkbox-label">We certify compliance with SBP Prudential Regulations regarding Clean Exposure Limit.</label></div>
                        <div class="checkbox-group"><input type="checkbox" class="checkbox-input"><label class="checkbox-label">Foreign Exchange Exposure coverage undertaking attached.</label></div>
                        <div class="checkbox-group"><input type="checkbox" class="checkbox-input"><label class="checkbox-label">Directors/Sponsors are not beneficiaries of any loan write-off.</label></div>
                    </div>
                </div>

                <div class="form-section">
                    <h5>8. Required Attachments (SBP Requirement)</h5>
                    <div class="grid-2">
                        <div class="file-box" style="height: 100px; padding: 10px;">
                            <span style="font-size: 20px;">📊</span>
                            <span class="file-desc">Audited Accounts</span>
                            <span class="file-sub">Latest Year</span>
                        </div>
                        <div class="file-box" style="height: 100px; padding: 10px;">
                            <span style="font-size: 20px;">📜</span>
                            <span class="file-desc">Board Resolution</span>
                            <span class="file-sub">Borrowing Authority</span>
                        </div>
                    </div>
                </div>

            </div>

            <div style="margin-top: 20px; text-align: right; border-top: 1px solid #e2e8f0; padding-top: 20px;">
                <button class="modal-btn modal-btn-outline" style="width: auto; display: inline-block; margin-right: 10px;" onclick="closeCPModal()">Cancel</button>
                <button class="modal-btn modal-btn-teal" style="width: auto; display: inline-block;" onclick="submitCP()">Submit Detailed Application</button>
            </div>
        </div>
    </div>

    <div class="modal-overlay" id="tracking-modal">
        <div class="modal-card" style="text-align: center;">
            <div style="font-size: 50px; margin-bottom: 20px;">✅</div>
            <h2 style="color: var(--brand-navy); margin-bottom: 10px;">Application Submitted</h2>
            <p style="color: var(--text-muted); margin-bottom: 30px;">Your request has been forwarded to <strong id="track-bank-name">Bank</strong>. Tracking ID: SAH-2026-991</p>

            <div class="tracker-steps">
                <div class="t-step active"><div class="t-dot">1</div><div class="t-label">RM Review</div></div>
                <div class="t-step"><div class="t-dot">2</div><div class="t-label">Due Diligence</div></div>
                <div class="t-step"><div class="t-dot">3</div><div class="t-label">Final Approval</div></div>
                <div class="t-step"><div class="t-dot">4</div><div class="t-label">Decision</div></div>
                <div class="t-step"><div class="t-dot">5</div><div class="t-label">Disbursal</div></div>
            </div>

            <button class="modal-btn modal-btn-login" style="margin-top: 40px;" onclick="finishTracking()">Return to Dashboard</button>
        </div>
    </div>

    <div class="modal-overlay" id="detail-modal">
        <div class="modal-card"><span class="modal-close" onclick="closeDetailModal()">&times;</span><h2 id="modal-title">Feature Title</h2><div id="modal-body"></div></div>
    </div>

    <div class="modal-overlay" id="auth-modal">
        <div class="modal-card" id="auth-card-content"><span class="modal-close" onclick="closeAuthModal()">&times;</span>
            <div id="login-view">
                <div class="text-center" style="margin-bottom: 30px;"><img src="Logo.jpg" alt="SahlaX" style="height: 40px; margin: 0 auto 15px; display:block;" onerror="this.style.display='none'"><h2 style="margin-bottom: 10px;">Sign In</h2><p>Secure Corporate & Banking Portal</p></div>
                <div class="auth-toggle"><div class="toggle-btn active" id="btn-corp" onclick="toggleLoginRole('corp')">Corporate User</div><div class="toggle-btn" id="btn-bank" onclick="toggleLoginRole('bank')">Bank User</div></div>
                <div class="form-group"><label class="form-label">Official Email</label><input type="email" class="form-input" placeholder="name@company.com"></div>
                <div class="form-group"><label class="form-label">Password</label><input type="password" class="form-input" placeholder="••••••••"></div>
                <button class="modal-btn modal-btn-login" onclick="showTwoFactor()">Log In</button>
                <div class="text-center"><a style="font-size: 14px; color: var(--brand-teal); cursor: pointer;" onclick="showRegister()">Register Business Entity</a></div>
            </div>
            <div id="2fa-view" class="hidden text-center">
                <h2 style="margin-bottom: 15px;">2-Step Verification</h2><p style="margin-bottom: 25px;">Enter the 6-digit code sent to your official email/mobile.</p>
                <div class="form-group"><input type="text" class="form-input" placeholder="1 2 3 4 5 6" style="text-align: center; letter-spacing: 5px; font-size: 20px;"></div>
                <button class="modal-btn modal-btn-login" onclick="enterDashboard()">Verify & Proceed</button>
            </div>
            
            <div id="register-view" class="hidden">
                <div class="text-center" style="margin-bottom: 25px;"><h2 style="font-size: 24px;">Digital Corporate Onboarding</h2><p style="font-size: 14px; color: var(--text-muted);">SBP & SECP Compliant Registration</p></div>
                <div class="wizard-progress"><div class="step-dot active" id="dot-1"><span class="step-label">Entity</span>1</div><div class="step-dot" id="dot-2"><span class="step-label">Authority</span>2</div><div class="step-dot" id="dot-3"><span class="step-label">UBO</span>3</div><div class="step-dot" id="dot-4"><span class="step-label">Docs</span>4</div><div class="step-dot" id="dot-5"><span class="step-label">Review</span>5</div></div>
                
                <div id="step-1">
                    <div class="section-header"><h4>Entity Profile</h4><span>Step 1 of 5</span></div>
                    <div class="form-group"><label class="form-label">Registered Entity Name</label><input type="text" class="form-input" placeholder="As per SECP Incorporation"></div>
                    <div class="form-grid-2">
                        <div class="form-group"><label class="form-label">NTN</label><input type="text" class="form-input" placeholder="XXXXXXX-X"></div>
                        <div class="form-group"><label class="form-label">Incorporation No.</label><input type="text" class="form-input"></div>
                    </div>
                    <div class="form-grid-2">
                        <div class="form-group"><label class="form-label">Date of Incorporation</label><input type="date" class="form-input"></div>
                        <div class="form-group">
                            <label class="form-label">Entity Type</label>
                            <select class="form-input">
                                <option>Private Limited Company</option>
                                <option>Public Listed Company</option>
                                <option>Partnership / AOP</option>
                                <option>Sole Proprietorship</option>
                            </select>
                        </div>
                    </div>
                    <button class="modal-btn modal-btn-login" onclick="nextStep(2)">Next Step</button>
                    <div class="text-center"><a onclick="showLogin()" style="cursor:pointer; font-size:13px;">Cancel Registration</a></div>
                </div>

                <div id="step-2" class="hidden">
                    <div class="section-header"><h4>Board Authority</h4><span>Step 2 of 5</span></div>
                    <div class="form-group"><label class="form-label">CEO / Principal Officer Name</label><input type="text" class="form-input"></div>
                    <div class="form-grid-2">
                        <div class="form-group"><label class="form-label">CNIC</label><input type="text" class="form-input" placeholder="42201-1234567-1"></div>
                        <div class="form-group"><label class="form-label">Designation</label><input type="text" class="form-input" value="Chief Executive Officer"></div>
                    </div>
                    <div class="form-group">
                        <label class="form-label">Board Resolution Date (Account Opening)</label>
                        <input type="date" class="form-input">
                    </div>
                    <div class="grid-2" style="gap:15px;"><button class="modal-btn modal-btn-outline" onclick="nextStep(1)">Back</button><button class="modal-btn modal-btn-login" onclick="nextStep(3)">Next</button></div>
                </div>

                <div id="step-3" class="hidden">
                    <div class="section-header"><h4>Ultimate Beneficial Owners (UBO)</h4><span>Step 3 of 5</span></div>
                    <p style="font-size:13px; margin-bottom:15px; color:#64748b;">List natural persons owning ≥25% shares.</p>
                    <div class="form-group"><label class="form-label">UBO Name (1)</label><input type="text" class="form-input"></div>
                    <div class="form-grid-2">
                         <div class="form-group"><label class="form-label">CNIC/Passport</label><input type="text" class="form-input"></div>
                         <div class="form-group"><label class="form-label">% Shareholding</label><input type="number" class="form-input" placeholder="%"></div>
                    </div>
                    <button class="btn btn-primary" style="padding: 8px 15px; font-size: 12px; margin-bottom: 20px;">+ Add Another UBO</button>
                    <div class="grid-2" style="gap:15px;"><button class="modal-btn modal-btn-outline" onclick="nextStep(2)">Back</button><button class="modal-btn modal-btn-login" onclick="nextStep(4)">Next</button></div>
                </div>

                <div id="step-4" class="hidden">
                    <div class="section-header"><h4>Digital Documents</h4><span>Step 4 of 5</span></div>
                    <div class="grid-3" style="margin-bottom: 20px;">
                        <div class="file-box">
                            <span class="file-icon">📜</span>
                            <span class="file-desc">Certificate of Inc.</span>
                            <span class="file-sub">Upload PDF</span>
                        </div>
                        <div class="file-box">
                            <span class="file-icon">⚖️</span>
                            <span class="file-desc">MOA / AOA</span>
                            <span class="file-sub">Upload PDF</span>
                        </div>
                        <div class="file-box">
                            <span class="file-icon">📊</span>
                            <span class="file-desc">Audited Financials</span>
                            <span class="file-sub">Last 2 Years</span>
                        </div>
                    </div>
                    <div class="checkbox-group"><input type="checkbox" class="checkbox-input" checked><label class="checkbox-label">I certify documents are original.</label></div>
                    <div class="grid-2" style="gap:15px;"><button class="modal-btn modal-btn-outline" onclick="nextStep(3)">Back</button><button class="modal-btn modal-btn-login" onclick="nextStep(5)">Next</button></div>
                </div>

                <div id="step-5" class="hidden">
                    <div class="section-header"><h4>Final Review</h4><span>Step 5 of 5</span></div>
                    <div style="background:#f1f5f9; padding:15px; border-radius:10px; margin-bottom:20px;">
                        <ul style="font-size:14px; color:#334155;">
                            <li><strong>Entity:</strong> Engro Corporation Limited</li>
                            <li><strong>Type:</strong> Public Listed Company</li>
                            <li><strong>Authority:</strong> CEO Verified</li>
                            <li><strong>Docs:</strong> 3 Files Uploaded</li>
                        </ul>
                    </div>
                    <div class="checkbox-group"><input type="checkbox" class="checkbox-input"><label class="checkbox-label">I agree to SahlaX Terms of Use & Privacy Policy.</label></div>
                    <div class="grid-2" style="gap:15px;"><button class="modal-btn modal-btn-outline" onclick="nextStep(4)">Back</button><button class="modal-btn modal-btn-teal" onclick="alert('Registration Request Submitted for Approval')">Submit Registration</button></div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // --- 1. ANIMATION ---
        const canvas = document.getElementById('neural-canvas');
        const ctx = canvas.getContext('2d');
        let w, h, particles = [];
        const config = { particleCount: 55, connectionDist: 190, mouseDist: 250, speedBase: 0.65, colors: { nodes: '#1B1F3B', lines: '11, 137, 130', fill: '0, 184, 169' } };
        let mouse = { x: null, y: null };
        function init() { const dpr = window.devicePixelRatio || 1; w = window.innerWidth; h = window.innerHeight; canvas.width = w * dpr; canvas.height = h * dpr; ctx.scale(dpr, dpr); canvas.style.width = w + 'px'; canvas.style.height = h + 'px'; particles = []; for (let i = 0; i < config.particleCount; i++) particles.push(new Particle()); }
        window.addEventListener('resize', init); window.addEventListener('mousemove', (e) => { mouse.x = e.clientX; mouse.y = e.clientY; }); window.addEventListener('mouseout', () => { mouse.x = null; mouse.y = null; });
        class Particle { constructor() { this.x = Math.random() * w; this.y = Math.random() * h; this.vx = (Math.random() - 0.5) * config.speedBase; this.vy = (Math.random() - 0.5) * config.speedBase; this.sizeBase = Math.random() * 2.5 + 1.5; this.size = this.sizeBase; this.pulseAngle = Math.random() * Math.PI * 2; this.pulseSpeed = 0.01 + Math.random() * 0.015; } update() { this.x += this.vx; this.y += this.vy; if (this.x < 0 || this.x > w) this.vx *= -1; if (this.y < 0 || this.y > h) this.vy *= -1; if (mouse.x != null) { let dx = mouse.x - this.x; let dy = mouse.y - this.y; let distance = Math.sqrt(dx*dx + dy*dy); if (distance < config.mouseDist) { const force = (config.mouseDist - distance) / config.mouseDist; this.vx -= (dx / distance) * force * 0.03 * 1.2; this.vy -= (dy / distance) * force * 0.03 * 1.2; } } this.pulseAngle += this.pulseSpeed; this.size = this.sizeBase + Math.sin(this.pulseAngle) * 0.5; } draw() { ctx.beginPath(); ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2); ctx.fillStyle = config.colors.nodes; ctx.fill(); } }
        function animate() { ctx.clearRect(0, 0, w, h); particles.forEach(p => p.update()); for (let i = 0; i < particles.length; i++) { for (let j = i + 1; j < particles.length; j++) { const p1 = particles[i]; const p2 = particles[j]; const dx = p1.x - p2.x; const dy = p1.y - p2.y; const dist = Math.sqrt(dx*dx + dy*dy); if (dist < config.connectionDist) { ctx.beginPath(); const opacity = 1 - (dist / config.connectionDist); ctx.strokeStyle = `rgba(${config.colors.lines}, ${opacity * 0.2})`; ctx.lineWidth = 1; ctx.moveTo(p1.x, p1.y); ctx.lineTo(p2.x, p2.y); ctx.stroke(); for (let k = j + 1; k < particles.length; k++) { const p3 = particles[k]; const dx2 = p2.x - p3.x; const dy2 = p2.y - p3.y; const dist2 = Math.sqrt(dx2*dx2 + dy2*dy2); const dx3 = p1.x - p3.x; const dy3 = p1.y - p3.y; const dist3 = Math.sqrt(dx3*dx3 + dy3*dy3); if (dist2 < config.connectionDist && dist3 < config.connectionDist) { ctx.beginPath(); ctx.moveTo(p1.x, p1.y); ctx.lineTo(p2.x, p2.y); ctx.lineTo(p3.x, p3.y); ctx.closePath(); const triOpacity = (opacity + (1 - dist2/config.connectionDist) + (1 - dist3/config.connectionDist)) / 3; ctx.fillStyle = `rgba(${config.colors.fill}, ${triOpacity * 0.05})`; ctx.fill(); } } } } } particles.forEach(p => p.draw()); requestAnimationFrame(animate); }
        init(); animate();

        // --- 2. STATIC CONTENT (Landing) ---
        const contentDB = {
            // Updated Section 1: Digital Financing (Detailed Popups)
            'origination': { 
                title: "Digital Credit Proposal Origination and Transaction Execution", 
                body: `<h3>Unified Origination Workflow</h3>
                        <p>Our platform standardizes the origination process by integrating data directly from ERP systems and bank APIs. This reduces manual entry errors and speeds up the application process by 60%.</p>
                        <ul>
                            <li>Automated eligibility checks against bank credit policies.</li>
                            <li>Standardized Application Forms (SAF) across all partner banks.</li>
                            <li>Digital signature integration for board resolutions and authority letters.</li>
                        </ul>` 
            },
            'docs': { 
                title: "Centralized Digital Documentation", 
                body: `<h3>Secure & Immutable Vault</h3>
                        <p>A centralized repository that ensures all parties view the same version of legal and financial documents. Version control is strictly enforced to prevent version mismatch disputes.</p>
                        <ul>
                            <li>Audit-grade timestamping for every upload and download.</li>
                            <li>Role-based viewing rights for legal, credit, and audit teams.</li>
                            <li>Automated expiry tracking for insurance and valuation reports.</li>
                        </ul>` 
            },
            'visibility': { 
                title: "Real-Time Credit Proposal and Transaction Visibility", 
                body: `<h3>Live Transaction Status</h3>
                        <p>Gain unprecedented transparency into the banking backend. Track your application as it moves through Risk, Credit, and Compliance departments in real-time.</p>
                        <ul>
                            <li>Granular status updates (e.g., "Pending Risk Review").</li>
                            <li>Automated alerts for clarification requests from bankers.</li>
                            <li>Dashboard visualization of total liquidity position across all banks.</li>
                        </ul>` 
            },
            'shariah': { 
                title: "Controlled Execution Sequencing", 
                body: `<h3>Enforced Process Integrity</h3>
                        <p>The platform technically enforces the correct order of operations, particularly critical for Islamic Finance and complex structured products. Steps cannot be skipped or performed out of order.</p>
                        <ul>
                            <li>Prevents "asset possession before purchase" scenarios.</li>
                            <li>Mandatory evidence uploads at each stage before the next stage unlocks.</li>
                            <li>Automated generation of execution reports for internal audit.</li>
                        </ul>` 
            },

            // Updated Section 2: Institutional Execution Capabilities (Detailed Popups)
            'protocol': { 
                title: "Credit Proposal & Approval Management", 
                body: `<h3>Standardized Approval Protocols</h3>
                        <p>Manage the entire lifecycle of a Credit Proposal (CP) from initial drafting to final sanction advice. The system maintains a complete thread of clarifications and amendments.</p>
                        <ul>
                            <li>Digital CP circulation to Credit Committees.</li>
                            <li>Formalized "Query & Response" modules to reduce email clutter.</li>
                            <li>Version-controlled draft history with redlining capabilities.</li>
                        </ul>` 
            },
            'execution': { 
                title: "Credit Facility Execution & Monitoring", 
                body: `<h3>Workflow-Driven Execution</h3>
                        <p>Once a limit is sanctioned, the system generates a specific execution workflow based on the facility type (e.g., Running Finance, LC, Musharakah).</p>
                        <ul>
                            <li>Mandatory checkpoints for security perfection (e.g., Charge Registration).</li>
                            <li>Automated calculation of drawing power based on stock reports.</li>
                            <li>Integration with collateral management agencies.</li>
                        </ul>` 
            },
            'governance': { 
                title: "Shariah Compliance Management", 
                body: `<h3>Shariah-Tech Integration</h3>
                        <p>SahlaX aligns strictly with AAOIFI standards. The platform ensures that the digital execution of Islamic products mirrors the physical reality of the trade.</p>
                        <ul>
                            <li>Digital Offer and Acceptance timestamps.</li>
                            <li>Geo-tagging for asset inspections.</li>
                            <li>Direct portal access for Shariah Auditors to review transaction logs.</li>
                        </ul>` 
            },
            'audit': { 
                title: "Regulatory & Audit Documentation Repository", 
                body: `<h3>Immutable Evidence Vault</h3>
                        <p>A single source of truth for external auditors and SBP inspectors. Every action taken on the platform is logged in a tamper-evident ledger.</p>
                        <ul>
                            <li>Transaction-linked tagging allows retrieval of all docs for a specific deal in one click.</li>
                            <li>Long-term archiving compliant with banking data retention laws.</li>
                            <li>Exportable audit trails in PDF and CSV formats.</li>
                        </ul>` 
            },
            'liquidity': { 
                title: "Credit Limits & Utilization Tracking", 
                body: `<h3>Unified Liquidity View</h3>
                        <p>CFOs get a consolidated view of their banking relationships. See total sanctioned limits, utilized amounts, and available headroom across the entire banking consortium.</p>
                        <ul>
                            <li>Real-time updates as transactions are executed.</li>
                            <li>Alerts for approaching limit expiries.</li>
                            <li>Historical utilization analysis for better forecasting.</li>
                        </ul>` 
            },
            'rbac': { 
                title: "User Roles & Access Controls", 
                body: `<h3>Strict Segregation of Duties</h3>
                        <p>The platform enforces the Maker-Checker-Approver model essential for corporate governance and fraud prevention.</p>
                        <ul>
                            <li>Granular permission sets (e.g., "Can View", "Can Initiate", "Can Approve").</li>
                            <li>Digital signatures required for high-value approvals.</li>
                            <li>IP-based restrictions and 2FA for sensitive actions.</li>
                        </ul>` 
            },

            // --- FULL SHARIAH COMPLIANCE FACILITY DETAILS (Expanded List) ---
            'sh_murabaha': {
                title: "Murabaha (Cost-Plus Financing)",
                body: `<h3>Raw Material & Asset Procurement</h3>
                        <p><strong>Purpose:</strong> Used for purchasing raw materials, inventory, or semi-finished goods.</p>
                        <p><strong>Structure:</strong> The Bank appoints the customer as an agent to purchase goods on its behalf. Once the bank acquires ownership (constructive or physical), it sells the goods to the customer at a marked-up price (Cost + Profit) on a deferred payment basis.</p>
                        <ul>
                            <li><strong>Tenor:</strong> Short to Medium Term (3-12 Months).</li>
                            <li><strong>Critical Step:</strong> Declaration of purchase and Offer/Acceptance must be sequenced correctly.</li>
                        </ul>`
            },
            'sh_musawamah': {
                title: "Musawamah (General Sale)",
                body: `<h3>General Trade Financing</h3>
                        <p><strong>Purpose:</strong> Similar to Murabaha but used when the cost price of the goods cannot be accurately ascertained or disclosed.</p>
                        <p><strong>Structure:</strong> A general sale of goods from the Bank to the Customer at a mutually agreed price, without reference to the cost price.</p>
                        <ul>
                            <li><strong>Application:</strong> Ideal for trading companies and finished goods financing where cost disclosure is sensitive.</li>
                        </ul>`
            },
            'sh_ijarah': {
                title: "Ijarah (Leasing)",
                body: `<h3>Asset Financing (Capex)</h3>
                        <p><strong>Purpose:</strong> Financing for Vehicles, Plant, Machinery, and Equipment.</p>
                        <p><strong>Structure:</strong> The Bank purchases the asset and leases it to the customer for a fixed period against periodic rental payments. The Bank retains ownership and risk of the asset, while the customer pays for the usufruct (right to use).</p>
                        <ul>
                            <li><strong>End of Term:</strong> Asset is usually gifted or sold at a token price to the customer via a separate agreement.</li>
                        </ul>`
            },
            'sh_running_musharakah': {
                title: "Running Musharakah",
                body: `<h3>Working Capital Financing</h3>
                        <p><strong>Purpose:</strong> Daily working capital management (Islamic alternative to Overdraft/Running Finance).</p>
                        <p><strong>Structure:</strong> Based on Shirkat-ul-Aqd. The Bank and Customer form a partnership in the customer's core business. The Bank invests funds, and profit is shared based on a pre-agreed ratio. Loss is shared strictly in proportion to the capital contribution.</p>
                        <ul>
                            <li><strong>Mechanism:</strong> Daily product checking allows flexibility in drawing and depositing funds.</li>
                        </ul>`
            },
            'sh_diminishing_musharakah': {
                title: "Diminishing Musharakah",
                body: `<h3>Long Term Asset Financing</h3>
                        <p><strong>Purpose:</strong> Financing for Factory Construction, Large Machinery, or Real Estate.</p>
                        <p><strong>Structure:</strong> Joint ownership of an asset. The Customer rents the Bank's share of the asset while simultaneously purchasing units of the Bank's share periodically. Eventually, the Customer becomes the sole owner.</p>
                        <ul>
                            <li><strong>Tenor:</strong> Long Term (3-10 Years).</li>
                            <li><strong>Components:</strong> Joint Ownership Agreement + Lease Agreement + Unit Purchase undertaking.</li>
                        </ul>`
            },
            'sh_istisna': {
                title: "Istisna (Manufacturing Contract)",
                body: `<h3>Manufacturing & Construction Financing</h3>
                        <p><strong>Purpose:</strong> Financing the manufacturing of goods or construction of assets (e.g., Pre-shipment Export Financing).</p>
                        <p><strong>Structure:</strong> The customer orders the bank to manufacture specific goods. The bank acts as the manufacturer (using the customer or a third party as a sub-contractor). Payment can be flexible (progress payments).</p>
                        <ul>
                            <li><strong>Key Feature:</strong> Goods do not need to exist at the time of the contract.</li>
                        </ul>`
            },
            'sh_salam': {
                title: "Salam (Forward Sale)",
                body: `<h3>Agriculture & Commodity Financing</h3>
                        <p><strong>Purpose:</strong> Financing for farmers or commodity traders to meet liquidity needs before harvest/production.</p>
                        <p><strong>Structure:</strong> The Bank pays the full price in advance for goods to be delivered at a future date. The goods must be fungible (standardized) like wheat, rice, or sugar.</p>
                        <ul>
                            <li><strong>Requirement:</strong> Full spot payment by the Bank is mandatory.</li>
                        </ul>`
            },
            'sh_tijarah': {
                title: "Tijarah (Finished Goods Financing)",
                body: `<h3>Liquidity against Inventory</h3>
                        <p><strong>Purpose:</strong> Generating cash flow against finished goods inventory (Post-production financing).</p>
                        <p><strong>Structure:</strong> The Bank purchases finished goods from the customer on a spot payment basis (providing liquidity) and appoints the customer as an agent to sell these goods in the market.</p>
                        <ul>
                            <li><strong>Outcome:</strong> Customer gets cash immediately; Bank gets profit from the market sale.</li>
                        </ul>`
            },
            'sh_wakalah': {
                title: "Wakalah (Agency)",
                body: `<h3>Letter of Credit & Investment</h3>
                        <p><strong>Purpose:</strong> Import financing (Letter of Credit) or Investment Management.</p>
                        <p><strong>Structure:</strong> The Bank acts as an agent (Wakil) for the customer (Muwakkil) to perform a specific task (e.g., paying an exporter) for a fixed fee.</p>
                        <ul>
                            <li><strong>Usage:</strong> Widely used in Wakalah-Istithmar for treasury investments.</li>
                        </ul>`
            },
            'sh_kafalah': {
                title: "Kafalah (Guarantee)",
                body: `<h3>Bank Guarantees</h3>
                        <p><strong>Purpose:</strong> Performance Bonds, Bid Bonds, and Shipping Guarantees.</p>
                        <p><strong>Structure:</strong> The Bank provides a guarantee to a third party on behalf of the customer. The Bank may charge a fee for the service of providing the guarantee, but not for the loan amount itself.</p>
                        <ul>
                            <li><strong>Constraint:</strong> The underlying transaction being guaranteed must be Shariah-compliant.</li>
                        </ul>`
            },
            'sh_mudarabah': {
                title: "Mudarabah",
                body: `<h3>Investment Partnership</h3>
                        <p><strong>Purpose:</strong> Deposit Management or Specialized Investment Funds.</p>
                        <p><strong>Structure:</strong> A partnership where one party provides capital (Rabb-ul-Maal - usually the Bank/Depositor) and the other provides expertise/management (Mudarib). Profit is shared on an agreed ratio; financial loss is borne solely by the capital provider.</p>`
            },
            'sh_tawarruq': {
                title: "Tawarruq (Commodity Murabaha)",
                body: `<h3>Monetization & Treasury</h3>
                        <p><strong>Purpose:</strong> Immediate cash liquidity or interbank borrowing.</p>
                        <p><strong>Structure:</strong> The Customer buys a commodity from the Bank on deferred payment (Murabaha) and immediately sells it to a third party in the market for spot cash.</p>
                        <ul>
                            <li><strong>Note:</strong> Used when other modes are not feasible; subject to strict Shariah Board controls.</li>
                        </ul>`
            },

            // --- LEADERSHIP BIO ---
            'ceo': {
                title: "Ahmad Jafar - President & CEO",
                body: `<h3>Executive Leadership</h3>
                        <p>Ahmad Jafar serves as the President & CEO of SahlaX. He leads the platform’s strategy, combining Islamic finance expertise with fintech innovation to enable compliant, efficient execution.</p>
                        <p>Under his leadership, SahlaX is transforming how corporations and banks interact.</p>
                        <div style="margin-top: 20px; padding: 15px; background: #f0fdfc; border-radius: 8px; border: 1px solid #ccfbf1;">
                            <strong>Authenticated Researcher Profile:</strong><br>
                            <a href="https://orcid.org/0000-0003-1895-5617" target="_blank" style="color: var(--brand-teal); text-decoration: underline;">https://orcid.org/0000-0003-1895-5617</a>
                        </div>`
            },

            // Footer Links
            'privacy': { 
                title: "Privacy Policy", 
                body: `<p>SahlaX is committed to protecting your corporate data integrity. This policy outlines our data handling practices compliant with State Bank of Pakistan (SBP) regulations.</p>
                        <h3>Data Collection</h3>
                        <ul><li>We collect corporate financial data, director profiles, and credit history solely for financing execution.</li></ul>
                        <h3>Data Security</h3>
                        <ul><li>All data is encrypted at rest and in transit using AES-256 encryption.</li><li>Access is restricted to authorized bank and corporate personnel only.</li></ul>` 
            },
            'terms': { 
                title: "Terms of Use", 
                body: `<p>By accessing SahlaX, you agree to the following terms governing the digital execution of financial instruments.</p>
                        <h3>Authorized Use</h3>
                        <ul><li>The platform is for authorized corporate and banking representatives only.</li><li>Sharing credentials is strictly prohibited and constitutes a breach of security protocols.</li></ul>
                        <h3>Liability</h3>
                        <ul><li>SahlaX acts as a technical enabler. The final credit decision rests solely with the financing bank.</li></ul>` 
            },
            'gov_frame': { 
                title: "Governance Framework", 
                body: `<p>Our operational framework ensures strict adherence to regulatory and Shariah standards.</p>
                        <h3>Shariah Compliance</h3>
                        <ul><li>All execution workflows are audited by an independent Shariah Supervisory Board.</li><li>Workflows align with AAOIFI standards for Islamic Financial Institutions.</li></ul>
                        <h3>Regulatory Compliance</h3>
                        <ul><li>The system includes built-in checks for SBP Prudential Regulations (Corporate/Commercial).</li></ul>` 
            }
        };

        // --- 3. BANK DATA (Comprehensive List of Pakistani Banks) ---
        const banks = [
            // Public Sector
            {name: "National Bank of Pakistan (NBP)", logo: "NBP"},
            {name: "The Bank of Punjab (BOP)", logo: "BOP"},
            {name: "Sindh Bank", logo: "SND"},
            {name: "Bank of Khyber", logo: "BOK"},
            {name: "First Women Bank", logo: "FWB"},
            // Large Private
            {name: "Habib Bank Limited (HBL)", logo: "HBL"},
            {name: "United Bank Limited (UBL)", logo: "UBL"},
            {name: "MCB Bank", logo: "MCB"},
            {name: "Allied Bank Limited (ABL)", logo: "ABL"},
            {name: "Bank Alfalah", logo: "BAF"},
            // Islamic
            {name: "Meezan Bank", logo: "MZN"},
            {name: "BankIslami Pakistan", logo: "BIP"},
            {name: "Dubai Islamic Bank", logo: "DIB"},
            {name: "Al Baraka Bank", logo: "ABK"},
            {name: "MCB Islamic Bank", logo: "MIB"},
            // Mid-Tier / Others
            {name: "Faysal Bank", logo: "FBL"},
            {name: "Askari Bank", logo: "AKB"},
            {name: "Habib Metropolitan Bank", logo: "HMB"},
            {name: "Soneri Bank", logo: "SNR"},
            {name: "JS Bank", logo: "JSB"},
            {name: "Bank Makramah (Summit)", logo: "BML"},
            {name: "Silkbank", logo: "SLK"},
            {name: "Samba Bank", logo: "SBA"},
            // Foreign
            {name: "Standard Chartered Bank", logo: "SCB"},
            {name: "Citibank N.A.", logo: "CTB"},
            {name: "Deutsche Bank", logo: "DB"},
            {name: "Industrial & Comm Bank China", logo: "ICBC"},
            {name: "Bank of China", logo: "BOC"},
            // Specialized/Micro (Optional but good for completeness)
            {name: "SME Bank", logo: "SME"},
            {name: "Zarai Taraqiati Bank (ZTBL)", logo: "ZTB"}
        ];

        // --- 4. LOGIC ---
        function openDetailModal(key) { const data = contentDB[key]; if(data) { document.getElementById('modal-title').innerText = data.title; document.getElementById('modal-body').innerHTML = data.body; document.getElementById('detail-modal').style.display = 'flex'; } }
        function closeDetailModal() { document.getElementById('detail-modal').style.display = 'none'; }

        // Auth & Navigation
        function openAuthModal() { 
            document.getElementById('auth-card-content').classList.remove('modal-lg');
            hideAllAuthViews();
            document.getElementById('login-view').classList.remove('hidden');
            document.getElementById('auth-modal').style.display = 'flex'; 
        }
        function closeAuthModal() { document.getElementById('auth-modal').style.display = 'none'; }

        function showTwoFactor() {
            hideAllAuthViews();
            document.getElementById('2fa-view').classList.remove('hidden');
        }

        function showRegister() {
            document.getElementById('auth-card-content').classList.add('modal-lg');
            hideAllAuthViews();
            document.getElementById('register-view').classList.remove('hidden');
            nextStep(1); 
        }

        function showLogin() {
            document.getElementById('auth-card-content').classList.remove('modal-lg');
            hideAllAuthViews();
            document.getElementById('login-view').classList.remove('hidden');
        }

        // --- DASHBOARD LOGIC (View Switcher) ---
        function enterDashboard() {
            document.getElementById('auth-modal').style.display = 'none'; // Close login modal
            document.getElementById('landing-container').style.display = 'none'; // Hide Landing Page
            document.getElementById('dashboard-container').classList.remove('hidden'); // Show Dashboard
        }

        function logout() {
            location.reload(); // Simple reload to "logout"
        }

        function switchView(viewName, navElement) {
            // 1. Hide all views
            const views = ['dashboard', 'applications', 'facilities', 'shariah', 'documents'];
            views.forEach(v => {
                document.getElementById('view-' + v).classList.add('hidden');
            });

            // 2. Show selected view
            document.getElementById('view-' + viewName).classList.remove('hidden');

            // 3. Update Nav Active State
            const navItems = document.querySelectorAll('.dash-sidebar .nav-item');
            navItems.forEach(item => item.classList.remove('active'));
            if(navElement) navElement.classList.add('active');
        }

        // --- BANK MARKETPLACE LOGIC ---
        function openBankMarketplace() {
            document.getElementById('bank-modal').style.display = 'flex';
            renderBanks(banks);
        }
        function closeBankModal() { document.getElementById('bank-modal').style.display = 'none'; }

        function renderBanks(bankList) {
            const container = document.getElementById('bank-list-container');
            container.innerHTML = '';
            bankList.forEach(bank => {
                const div = document.createElement('div');
                div.className = 'bank-card';
                div.innerHTML = `<div class="bank-logo">${bank.logo}</div><div class="bank-name">${bank.name}</div>`;
                div.onclick = () => openCPForm(bank.name); // Click bank -> Open Form
                container.appendChild(div);
            });
        }

        function filterBanks(query) {
            const filtered = banks.filter(b => b.name.toLowerCase().includes(query.toLowerCase()));
            renderBanks(filtered);
        }

        // --- CP FORM LOGIC ---
        let selectedBank = "";
        function openCPForm(bankName) {
            selectedBank = bankName;
            document.getElementById('bank-modal').style.display = 'none'; // Close list
            document.getElementById('cp-target-bank').innerText = bankName;
            document.getElementById('cp-form-modal').style.display = 'flex'; // Open Form
        }
        function closeCPModal() { document.getElementById('cp-form-modal').style.display = 'none'; }

        // --- TRACKING LOGIC ---
        function submitCP() {
            const amt = document.getElementById('cp-amount').value;
            const type = document.getElementById('cp-type').value;
            if(!amt) { alert("Please enter an amount"); return; }

            document.getElementById('cp-form-modal').style.display = 'none';
            document.getElementById('track-bank-name').innerText = selectedBank;
            document.getElementById('tracking-modal').style.display = 'flex'; // Show Tracking Success

            // Add to Dashboard Table
            addRequestToDashboard(selectedBank, type, amt);
        }

        function finishTracking() {
            document.getElementById('tracking-modal').style.display = 'none';
            // Ensure we return to dashboard view
            const dashNav = document.querySelectorAll('.dash-sidebar .nav-item')[0];
            switchView('dashboard', dashNav);
        }

        function addRequestToDashboard(bank, type, amount) {
            const tbody = document.getElementById('pipeline-body');
            const row = document.createElement('tr');
            const date = new Date().toLocaleDateString('en-US', {month:'short', day:'numeric', year:'numeric'});
            const formattedAmt = new Intl.NumberFormat().format(amount);
            
            row.innerHTML = `
                <td style="font-weight: 600;">${bank}</td>
                <td>${type}</td>
                <td>${formattedAmt}</td>
                <td>${date}</td>
                <td><span class="status-badge st-review">RM Review</span></td>
                <td><a href="#" style="color:var(--brand-teal); font-size:13px; font-weight:600;">View Details</a></td>
            `;
            tbody.insertBefore(row, tbody.firstChild);
        }

        // Helper
        function hideAllAuthViews() {
            ['login-view', '2fa-view', 'register-view'].forEach(id => document.getElementById(id).classList.add('hidden'));
        }

        // --- REGISTER WIZARD LOGIC ---
        function nextStep(step) {
            for(let i=1; i<=5; i++) document.getElementById('step-'+i).classList.add('hidden');
            document.getElementById('step-' + step).classList.remove('hidden');
            for(let i=1; i<=5; i++) {
                const dot = document.getElementById('dot-'+i);
                dot.classList.remove('active', 'completed');
                if(i < step) dot.classList.add('completed');
                if(i === step) dot.classList.add('active');
            }
        }
        function toggleLoginRole(role) {
            document.getElementById('btn-corp').classList.remove('active');
            document.getElementById('btn-bank').classList.remove('active');
            document.getElementById('btn-' + role).classList.add('active');
        }

        window.onclick = function(event) { if (event.target.classList.contains('modal-overlay')) event.target.style.display = "none"; }
    </script>
</body>
</html>
