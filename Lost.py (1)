#!/usr/bin/env python3
"""
██╗      ██████╗ ███████╗████████╗
██║     ██╔═══██╗██╔════╝╚══██╔══╝
██║     ██║   ██║███████╗   ██║   
██║     ██║   ██║╚════██║   ██║   
███████╗╚██████╔╝███████║   ██║   
╚══════╝ ╚═════╝ ╚══════╝   ╚═╝   

F U Z Z E R   ·   D A S T   ·   S C A N N E R
Automated DAST Scanner - LostFuzzer v3.0
Author: KaisarYetiandi
"""

import os
import sys
import json
import yaml
import time
import signal
import shutil
import hashlib
import logging
import datetime
import tempfile
import threading
import subprocess
import urllib.parse
from pathlib import Path
from typing import Dict, List, Optional, Tuple, Union, Any
from concurrent.futures import ThreadPoolExecutor, as_completed
from dataclasses import dataclass, field, asdict
from collections import defaultdict
import re
import requests
from urllib3.exceptions import InsecureRequestWarning
from bs4 import BeautifulSoup
import colorama
from colorama import Fore, Back, Style
from tqdm import tqdm
import pickle
import telebot

requests.packages.urllib3.disable_warnings(InsecureRequestWarning)
colorama.init(autoreset=True)

class Colors:
    R = '\033[0m'
    B = '\033[1m'
    DIM = '\033[2m'
    IT = '\033[3m'
    BLINK = '\033[5m'
    
    C0 = '\033[38;5;16m'
    C1 = '\033[38;5;196m'
    C2 = '\033[38;5;203m'
    C3 = '\033[38;5;209m'
    C4 = '\033[38;5;215m'
    C5 = '\033[38;5;221m'
    CY = '\033[38;5;51m'
    CG = '\033[38;5;118m'
    CW = '\033[38;5;255m'
    CG2 = '\033[38;5;123m'
    CB = '\033[38;5;45m'
    CO = '\033[38;5;220m'
    CP = '\033[38;5;141m'
    CL = '\033[38;5;183m'
    CM = '\033[38;5;213m'
    CT = '\033[38;5;159m'

C = Colors()

@dataclass
class Config:
    """Main configuration class"""
    target: str = ""
    threads: int = 50
    timeout: int = 30
    retries: int = 3
    rate_limit: int = 100
    user_agent: str = "LostFuzzer/3.0"
    proxy: Optional[str] = None
    output_dir: str = "recon"  
    config_file: str = "config.yaml"
    checkpoint_file: str = ".checkpoint"
    chaos_api_key: str = "39ecd114-f3c8-4551-89c0-e6f0ac30577a"  
    telegram_token: str = ""
    telegram_chat_id: str = ""
    
    tools: Dict[str, str] = field(default_factory=dict)
    delay: float = 0.1

    def __post_init__(self):
        """Auto-detect tool paths"""
        if not self.tools:
            self.detect_tools()
        # Load Chaos API key from env
        if not self.chaos_api_key:
            self.chaos_api_key = os.environ.get("CHAOS_API_KEY", "")

    def detect_tools(self):
        """Detect installed tools - prefer Go binaries over Python wrappers"""
        go_bin = Path.home() / "go" / "bin"
        local_bin = Path.home() / ".local" / "bin"

        # ProjectDiscovery tools - check Go bin first (avoid Python wrapper conflicts)
        pd_tools = {
            "subfinder": "subfinder",
            "dnsx": "dnsx",
            "httpx": "httpx",
            "katana": "katana",
            "nuclei": "nuclei",
            "gau": "gau",
            "waybackurls": "waybackurls",
            "naabu": "naabu",
            "gowitness": "gowitness",
        }

        # Other tools
        other_tools = {
            "assetfinder": "assetfinder",
            "gf": "gf",
            "uro": "uro",
            "subzy": "subzy",
            "trufflehog": "trufflehog",
            "ffuf": "ffuf",
            "dalfox": "dalfox",
            "sqlmap": "sqlmap",
        }

        # Check ProjectDiscovery tools in Go bin first
        for tool_name, binary in pd_tools.items():
            go_path = go_bin / binary
            if go_path.exists():
                self.tools[tool_name] = str(go_path)
            elif shutil.which(binary):
                self.tools[tool_name] = binary
            else:
                self.tools[tool_name] = binary  # default fallback

        # Check other tools
        for tool_name, binary in other_tools.items():
            if shutil.which(binary):
                self.tools[tool_name] = binary
            else:
                self.tools[tool_name] = binary
    
    def load_from_file(self, config_path: str):
        """Load configuration from YAML file"""
        try:
            with open(config_path, 'r') as f:
                data = yaml.safe_load(f)
                for key, value in data.items():
                    if hasattr(self, key):
                        setattr(self, key, value)
        except FileNotFoundError:
            pass
    
    def save_to_file(self, config_path: str):
        """Save configuration to YAML file"""
        with open(config_path, 'w') as f:
            yaml.dump(asdict(self), f, default_flow_style=False)

# Global bot instance
global_bot = None

class Logger:
    """Custom logger with file and console output"""
    
    def __init__(self, log_dir: str = "logs"):
        self.log_dir = Path(log_dir)
        self.log_dir.mkdir(parents=True, exist_ok=True)
        
        timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
        self.log_file = self.log_dir / f"lostfuzzer_{timestamp}.log"
        
        self.logger = logging.getLogger("LostFuzzer")
        self.logger.setLevel(logging.DEBUG)
        
        # File handler
        fh = logging.FileHandler(self.log_file)
        fh.setLevel(logging.DEBUG)
        fh.setFormatter(logging.Formatter('%(asctime)s - %(levelname)s - %(message)s'))
        
        # Console handler (errors only to keep UI clean)
        ch = logging.StreamHandler()
        ch.setLevel(logging.ERROR)
        ch.setFormatter(logging.Formatter('%(message)s'))
        
        self.logger.addHandler(fh)
        self.logger.addHandler(ch)
    
    def _send_telegram(self, msg: str):
        if global_bot:
            global_bot.send_msg(strip_ansi(msg))

    def info(self, msg: str):
        self.logger.info(msg)
        self._send_telegram(f"ℹ️ {msg}")
    
    def debug(self, msg: str):
        self.logger.debug(msg)
    
    def error(self, msg: str):
        self.logger.error(msg)
        self._send_telegram(f"❌ {msg}")
    
    def warning(self, msg: str):
        self.logger.warning(msg)
        self._send_telegram(f"⚠️ {msg}")


def strip_ansi(text: str) -> str:
    """Remove ANSI color codes from text"""
    ansi_escape = re.compile(r'\x1B(?:[@-Z\\-_]|\[[0-?]*[ -/]*[@-~])')
    return ansi_escape.sub('', text)

def center_text(text: str, width: Optional[int] = None) -> str:
    """Center text in terminal"""
    if width is None:
        width = shutil.get_terminal_size().columns
    clean = strip_ansi(text)
    padding = max(0, (width - len(clean)) // 2)
    return f"{' ' * padding}{text}"

def run_command(cmd: Union[str, List[str]], timeout: int = 300, 
                input_data: Optional[str] = None) -> Tuple[str, str, int]:
    """Run a shell command and return stdout, stderr, return code"""
    try:
        if isinstance(cmd, str):
            process = subprocess.Popen(
                cmd,
                shell=True,
                stdin=subprocess.PIPE if input_data else None,
                stdout=subprocess.PIPE,
                stderr=subprocess.PIPE,
                text=True
            )
        else:
            process = subprocess.Popen(
                cmd,
                stdin=subprocess.PIPE if input_data else None,
                stdout=subprocess.PIPE,
                stderr=subprocess.PIPE,
                text=True
            )
        
        stdout, stderr = process.communicate(input=input_data, timeout=timeout)
        return stdout, stderr, process.returncode
    except subprocess.TimeoutExpired:
        process.kill()
        stdout, stderr = process.communicate()
        return stdout or "", f"Timeout after {timeout}s", -1
    except Exception as e:
        return "", str(e), -1

def check_tool(tool_name: str) -> bool:
    """Check if a tool is installed"""
    return shutil.which(tool_name) is not None

def ensure_directory(path: Path):
    """Create directory if it doesn't exist"""
    path.mkdir(parents=True, exist_ok=True)

def count_lines_file(filepath: Path) -> int:
    """Count lines in a file"""
    if not filepath.exists():
        return 0
    try:
        with open(filepath, 'r', encoding='utf-8', errors='ignore') as f:
            return sum(1 for line in f if line.strip())
    except:
        return 0

def deduplicate_file(filepath: Path):
    """Remove duplicate lines from file"""
    if not filepath.exists():
        return
    try:
        with open(filepath, 'r', encoding='utf-8', errors='ignore') as f:
            lines = [line.strip() for line in f if line.strip()]
        unique = list(dict.fromkeys(lines))
        with open(filepath, 'w', encoding='utf-8') as f:
            f.write('\n'.join(unique))
    except Exception as e:
        pass

class Spinner:
    """Animated spinner for terminal - EXACTLY as original"""
    
    def __init__(self, message: str = ""):
        self.message = message
        self.frames = ['⠋', '⠙', '⠸', '⠴', '⠦', '⠇']
        self.colors = [C.C1, C.C2, C.C3, C.CO, C.CB, C.CY]
        self.stop_running = False
        self.thread = None
    
    def spin(self):
        """Spin animation"""
        i = 0
        while not self.stop_running:
            frame = self.frames[i % len(self.frames)]
            color = self.colors[i % len(self.colors)]
            sys.stdout.write(f"\r     {color}{C.B}{frame}{C.R}  {C.CW}{C.B}{self.message}{C.R}   ")
            sys.stdout.flush()
            time.sleep(0.08)
            i += 1
        sys.stdout.write(f"\r     {C.CG}{C.B}✔{C.R}  {C.CG}{C.B}{self.message}{C.R}   \n")
    
    def start(self):
        """Start spinner thread"""
        self.thread = threading.Thread(target=self.spin, daemon=True)
        self.thread.start()
    
    def stop(self):
        """Stop spinner"""
        self.stop_running = True
        if self.thread:
            self.thread.join(timeout=1)


def show_banner():
    """Display the LostFuzzer banner"""
    clear_screen()
    print()
    print(center_text(f"{C.C1}{C.B}  ██╗      ██████╗ ███████╗████████╗{C.R}"))
    print(center_text(f"{C.C2}{C.B}  ██║     ██╔═══██╗██╔════╝╚══██╔══╝{C.R}"))
    print(center_text(f"{C.C3}{C.B}  ██║     ██║   ██║███████╗   ██║   {C.R}"))
    print(center_text(f"{C.C4}{C.B}  ██║     ██║   ██║╚════██║   ██║   {C.R}"))
    print(center_text(f"{C.C5}{C.B}  ███████╗╚██████╔╝███████║   ██║   {C.R}"))
    print(center_text(f"{C.CO}{C.B}  ╚══════╝ ╚═════╝ ╚══════╝   ╚═╝   {C.R}"))
    print()
    print(center_text(f"{C.CY}{C.B}F U Z Z E R   ·   D A S T   ·   S C A N N E R{C.R}"))
    print()

def show_profile():
    """Display author profile"""
    print()
    print(center_text(f"{C.B}{C.C1}K A I S A R   Y E T I A N D I{C.R}"))
    print(center_text(f"{C.CG2}{C.B}Security Researcher  ·  Bug Hunter  ·  Tool Dev{C.R}"))
    print()

def clear_screen():
    """Clear terminal screen"""
    os.system('cls' if os.name == 'nt' else 'clear')

def step_header(num: int, title: str):
    """Display a step header"""
    print()
    print(f"  [ {num:02d} ] {title}")
    if global_bot: global_bot.send_msg(f"*Step {num}: {title}*")
    print()

def info_line(msg: str):
    """Display info message"""
    print(f"     [*] {msg}")

def success_line(msg: str):
    """Display success message"""
    print(f"     [+] {msg}")
    if global_bot: global_bot.send_msg(f"✅ {strip_ansi(msg)}")

def error_line(msg: str):
    """Display error message"""
    print(f"     [-] {msg}")
    if global_bot: global_bot.send_msg(f"❌ {strip_ansi(msg)}")

def warn_line(msg: str):
    """Display warning message"""
    print(f"     [!] {msg}")
    if global_bot: global_bot.send_msg(f"⚠️ {strip_ansi(msg)}")

def stat_box(label: str, value: str, color: str = C.CY):
    """Display a stat box"""
    print(f"     [*] {label:<22} : {value}")

def blinking_banner(duration: int = 3):
    """Display blinking banner"""
    end_time = time.time() + duration
    toggle = 0
    
    while time.time() < end_time:
        clear_screen()
        print()
        print()
        
        colors_list = [C.C1, C.C2, C.C3, C.C4, C.C5, C.CO]
        lines = [
            "  ██╗      ██████╗ ███████╗████████╗",
            "  ██║     ██╔═══██╗██╔════╝╚══██╔══╝",
            "  ██║     ██║   ██║███████╗   ██║   ",
            "  ██║     ██║   ██║╚════██║   ██║   ",
            "  ███████╗╚██████╔╝███████║   ██║   ",
            "  ╚══════╝ ╚═════╝ ╚══════╝   ╚═╝   "
        ]
        
        for i, line in enumerate(lines):
            if toggle == 0:
                print(center_text(f"{colors_list[i]}{C.B}{line}{C.R}"))
            else:
                print(center_text(f"{C.DIM}{colors_list[i]}{line}{C.R}"))
        
        print()
        if toggle == 0:
            print(center_text(f"{C.BLINK}{C.CY}{C.B}F U Z Z E R   ·   D A S T   ·   S C A N N E R{C.R}"))
        else:
            print(center_text(f"{C.DIM}{C.CY}F U Z Z E R   ·   D A S T   ·   S C A N N E R{C.R}"))
        
        toggle = 1 - toggle
        time.sleep(0.5)

# ============================================================================
# OUTPUT MANAGEMENT
# ============================================================================
class OutputManager:
    """Manage output directories and files - matches /recon structure"""

    def __init__(self, base_dir: Path, domain: str):
        self.base_dir = base_dir / domain
        # Flat structure like /recon skill
        self.files = {
            "subdomains": self.base_dir / "subdomains.txt",
            "live_hosts": self.base_dir / "live-hosts.txt",
            "urls": self.base_dir / "urls.txt",
            "js_files": self.base_dir / "js_files.txt",
            # gf classifications
            "xss": self.base_dir / "xss-candidates.txt",
            "ssrf": self.base_dir / "ssrf-candidates.txt",
            "idor": self.base_dir / "idor-candidates.txt",
            "sqli": self.base_dir / "sqli-candidates.txt",
            "redirect": self.base_dir / "redirect-candidates.txt",
            "lfi": self.base_dir / "lfi-candidates.txt",
            "rce": self.base_dir / "rce-candidates.txt",
            "ssti": self.base_dir / "ssti-candidates.txt",
            "interesting": self.base_dir / "interesting-candidates.txt",
            # Extra patterns
            "cors_jsonp": self.base_dir / "cors-jsonp-candidates.txt",
            "host_header": self.base_dir / "host-header-candidates.txt",
            "upload": self.base_dir / "upload-candidates.txt",
            "api_endpoints": self.base_dir / "api-endpoints.txt",
            "auth_endpoints": self.base_dir / "auth-endpoints.txt",
            "admin_panels": self.base_dir / "admin-panels.txt",
            # Nuclei
            "nuclei": self.base_dir / "nuclei.txt",
            "nuclei_cves": self.base_dir / "nuclei-cves.txt",
            "nuclei_misconfig": self.base_dir / "nuclei-misconfig.txt",
            "nuclei_exposed": self.base_dir / "nuclei-exposed.txt",
            # Secrets
            "js_secrets": self.base_dir / "js-secrets.txt",
            "trufflehog_js": self.base_dir / "trufflehog-js.txt",
            "secretfinder": self.base_dir / "secretfinder.txt",
            # Takeover
            "subzy": self.base_dir / "subzy.txt",
            # Source leaks
            "source_leaks": self.base_dir / "source-leaks.txt",
            # DNS/TLS
            "spf": self.base_dir / "spf.txt",
            "dmarc": self.base_dir / "dmarc.txt",
            "axfr": self.base_dir / "axfr.txt",
            "dns_issues": self.base_dir / "dns-issues.txt",
            "waf_status": self.base_dir / "waf-status.txt",
            "cloud_buckets": self.base_dir / "cloud-buckets.txt",
            # Reports
            "report": self.base_dir / "reports" / f"report_{domain}.html",
        }
        self.create_dirs()

    def create_dirs(self):
        """Create all output directories"""
        ensure_directory(self.base_dir)
        ensure_directory(self.base_dir / "reports")

    def get_file(self, key: str) -> Path:
        """Get file path by key"""
        return self.files.get(key, self.base_dir / key)


class ToolExecutor:
    """Execute external tools with proper version detection and fixes"""
    
    def __init__(self, config: Config, logger: Logger):
        self.config = config
        self.logger = logger

    def check_waf(self, url: str) -> Optional[str]:
        """Check for WAF presence using common headers."""
        try:
            # More comprehensive WAF header list
            waf_headers = [
                'cf-ray', 'x-cdn', 'x-iinfo', 'x-akamai-transformed', 'x-waf', 
                'x-denied', 'x-frame-options', 'x-content-type-options', 'x-xss-protection',
                'x-sucuri-id', 'x-sucuri-cache', 'x-sucuri-block', 'x-imperva-shared-code',
                'x-denied', 'x-proxy-id', 'server'
            ]
            
            response = requests.get(url, timeout=5, verify=False, allow_redirects=True)
            for header in waf_headers:
                if header in response.headers:
                    return header
            
            # Check for WAF-like responses (403/406/501)
            if response.status_code in [403, 406, 501]:
                return f"HTTP {response.status_code}"
                
        except:
            pass
        return None

    def adjust_rate_limit(self, waf_detected: bool):
        """Auto-adjust rate limit and threads if WAF is detected."""
        if waf_detected:
            self.logger.warning(f"WAF detected ({waf_detected}): Reducing speed.")
            self.config.threads = max(1, self.config.threads // 4)
            self.config.rate_limit = max(1, self.config.rate_limit // 4)
            self.config.delay = 1.5 
        else:
            self.config.delay = 0.1

    def execute_tool(self, tool_name: str, args: List[str],
                     timeout: int = 300, input_data: Optional[str] = None) -> Tuple[bool, str]:
        """Execute a tool"""
        tool_path = self.config.tools.get(tool_name, tool_name)

        if not check_tool(tool_path):
            self.logger.warning(f"Tool not found: {tool_name}")
            return False, ""

        cmd = [tool_path] + [str(a) for a in args if a]

        self.logger.debug(f"Command: {' '.join(cmd)}")

        stdout, stderr, returncode = run_command(cmd, timeout=timeout, input_data=input_data)

        # Check stderr for actual errors (not just warnings)
        if returncode != 0 and stderr:
            self.logger.debug(f"Tool {tool_name} stderr: {stderr[:300]}")

        return (returncode == 0 or bool(stdout.strip())), stdout

    def httpx_live_check(self, input_file: Path, output_file: Path) -> Tuple[bool, str]:
        """
        FIXED: Run httpx with proper syntax for different versions.

        httpx v1.0+ syntax:
            cat domains | httpx -silent
            httpx -l domains.txt -silent  (some versions)
            httpx -list domains.txt -silent (newer versions)
        """
        tool_path = self.config.tools.get("httpx", "httpx")

        if not check_tool(tool_path):
            return False, "httpx not found"

        # Read input domains
        with open(input_file, 'r', encoding='utf-8', errors='ignore') as f:
            domains = f.read()

        self.logger.debug(f"Running httpx with {count_lines_file(input_file)} domains")

        # METHOD 1: Pipe domains via stdin (works on all httpx versions)
        cmd = f"{tool_path} -silent -title -status-code -tech-detect -timeout 10 -o {output_file}"
        self.logger.debug(f"Method 1 (stdin): {cmd}")

        stdout, stderr, returncode = run_command(cmd, timeout=600, input_data=domains)

        if output_file.exists() and count_lines_file(output_file) > 0:
            self.logger.info(f"httpx Method 1 succeeded: {count_lines_file(output_file)} live hosts")
            return True, stdout

        # METHOD 2: Use -l flag (older httpx versions)
        cmd = f"{tool_path} -l {input_file} -silent -title -status-code -tech-detect -timeout 10 -o {output_file}"
        self.logger.debug(f"Method 2 (-l): {cmd}")

        stdout, stderr, returncode = run_command(cmd, timeout=600)

        if output_file.exists() and count_lines_file(output_file) > 0:
            self.logger.info(f"httpx Method 2 succeeded: {count_lines_file(output_file)} live hosts")
            return True, stdout

        # METHOD 3: Use -list flag (newest httpx versions)
        cmd = f"{tool_path} -list {input_file} -silent -title -status-code -tech-detect -timeout 10 -o {output_file}"
        self.logger.debug(f"Method 3 (-list): {cmd}")

        stdout, stderr, returncode = run_command(cmd, timeout=600)

        if output_file.exists() and count_lines_file(output_file) > 0:
            self.logger.info(f"httpx Method 3 succeeded: {count_lines_file(output_file)} live hosts")
            return True, stdout

        # If all methods failed but no errors, maybe httpx works differently
        if stderr:
            self.logger.debug(f"httpx errors: {stderr[:200]}")

        return False, ""

    def dnsx_resolve(self, input_file: Path, output_file: Path) -> Tuple[bool, str]:
        """Run dnsx to resolve subdomains"""
        tool_path = self.config.tools.get("dnsx", "dnsx")

        if not check_tool(tool_path):
            return False, "dnsx not found"

        with open(input_file, 'r', encoding='utf-8', errors='ignore') as f:
            domains = f.read()

        # dnsx via stdin
        cmd = f"{tool_path} -silent -timeout 5 -o {output_file}"
        stdout, stderr, returncode = run_command(cmd, timeout=300, input_data=domains)

        if output_file.exists() and count_lines_file(output_file) > 0:
            return True, stdout

        # Fallback: -l flag
        cmd = f"{tool_path} -l {input_file} -silent -timeout 5 -o {output_file}"
        stdout, stderr, returncode = run_command(cmd, timeout=300)

        if output_file.exists() and count_lines_file(output_file) > 0:
            return True, stdout

        return False, ""

    def katana_crawl(self, input_file: Path, output_file: Path, depth: int = 3) -> Tuple[bool, str]:
        """Run katana for active crawling"""
        tool_path = self.config.tools.get("katana", "katana")

        if not check_tool(tool_path):
            return False, "katana not found"

        with open(input_file, 'r', encoding='utf-8', errors='ignore') as f:
            urls = f.read()

        # katana via stdin
        cmd = f"{tool_path} -d {depth} -jc -kf all -silent -o {output_file}"
        stdout, stderr, returncode = run_command(cmd, timeout=600, input_data=urls)

        if output_file.exists() and count_lines_file(output_file) > 0:
            return True, stdout

        return False, ""

    def gf_patterns(self, input_file: Path, pattern: str, output_file: Path) -> Tuple[bool, str]:
        """Run gf with a specific pattern"""
        tool_path = self.config.tools.get("gf", "gf")

        if not check_tool(tool_path):
            return False, f"gf not found"

        with open(input_file, 'r', encoding='utf-8', errors='ignore') as f:
            urls = f.read()

        cmd = f"{tool_path} {pattern}"
        stdout, stderr, returncode = run_command(cmd, timeout=300, input_data=urls)

        if stdout.strip():
            with open(output_file, 'w') as f:
                f.write(stdout)
            return True, stdout

        return False, ""

    def nuclei_scan(self, input_file: Path, output_file: Path,
                    templates: Optional[str] = None, severity: Optional[str] = None) -> Tuple[bool, str]:
        """Run nuclei with proper syntax - supports template dir and severity"""
        tool_path = self.config.tools.get("nuclei", "nuclei")

        if not check_tool(tool_path):
            return False, "nuclei not found"

        with open(input_file, 'r', encoding='utf-8', errors='ignore') as f:
            urls = f.read()

        # Build command
        parts = [tool_path, "-silent", "-retries", "2", "-o", str(output_file)]
        if templates:
            parts.extend(["-t", templates])
        if severity:
            parts.extend(["-severity", severity])

        cmd = " ".join(parts)
        stdout, stderr, returncode = run_command(cmd, timeout=1200, input_data=urls)

        if output_file.exists():
            return True, stdout

        return False, ""

    def subzy_takeover(self, input_file: Path, output_file: Path) -> Tuple[bool, str]:
        """Run subzy for subdomain takeover"""
        tool_path = self.config.tools.get("subzy", "subzy")

        if not check_tool(tool_path):
            return False, "subzy not found"

        cmd = f"{tool_path} run --targets {input_file} --output {output_file}"
        stdout, stderr, returncode = run_command(cmd, timeout=300)

        if output_file.exists():
            return True, stdout

        return False, ""

    def trufflehog_scan(self, input_data: str) -> str:
        """Run trufflehog on input data (stdin)"""
        tool_path = self.config.tools.get("trufflehog", "trufflehog")

        if not check_tool(tool_path):
            return ""

        # trufflehog filesystem --json reads from stdin
        cmd = f"{tool_path} filesystem --json /dev/stdin"
        stdout, stderr, returncode = run_command(cmd, timeout=120, input_data=input_data)

        return stdout


class Reconnaissance:
    """Reconnaissance modules matching /recon pipeline exactly"""

    def __init__(self, config: Config, logger: Logger, executor: ToolExecutor, output: OutputManager):
        self.config = config
        self.logger = logger
        self.executor = executor
        self.output = output

    def subdomain_enumeration(self, domain: str) -> Optional[Path]:
        """Step 1: Subdomain Enumeration — Chaos API + subfinder + assetfinder"""
        step_header(1, "SUBDOMAIN ENUMERATION — Chaos + subfinder + assetfinder")
        info_line(f"Enumerating subdomains for {C.CO}{C.B}{domain}{C.R}...")
        print()

        output_file = self.output.get_file("subdomains")

        all_subs = set()

        # Chaos API
        if self.config.chaos_api_key:
            spinner = Spinner("Querying Chaos API...")
            spinner.start()
            try:
                url = f"https://dns.projectdiscovery.io/dns/{domain}/subdomains"
                headers = {"Authorization": self.config.chaos_api_key}
                resp = requests.get(url, headers=headers, timeout=30)
                if resp.status_code == 200:
                    data = resp.json()
                    for sub in data:
                        all_subs.add(sub.strip().lower())
                    self.logger.info(f"Chaos API found {len(data)} subdomains")
            except Exception as e:
                self.logger.debug(f"Chaos API error: {e}")
            spinner.stop()
            ok_count = len(all_subs)
            if ok_count > 0:
                success_line(f"Chaos API: {ok_count} subdomains")
        else:
            warn_line("CHAOS_API_KEY not set — skipping Chaos API")

        # subfinder
        if check_tool(self.config.tools.get("subfinder", "subfinder")):
            spinner = Spinner("Running subfinder...")
            spinner.start()
            success, stdout = self.executor.execute_tool(
                "subfinder", ["-d", domain, "-silent"], timeout=600
            )
            spinner.stop()
            if success and stdout:
                for line in stdout.split('\n'):
                    line = line.strip().lower()
                    if line:
                        all_subs.add(line)
                success_line(f"subfinder: +{len(stdout.split())} subdomains")
        else:
            warn_line("subfinder not installed")

        # assetfinder
        if check_tool(self.config.tools.get("assetfinder", "assetfinder")):
            spinner = Spinner("Running assetfinder...")
            spinner.start()
            success, stdout = self.executor.execute_tool(
                "assetfinder", ["--subs-only", domain], timeout=300
            )
            spinner.stop()
            if success and stdout:
                for line in stdout.split('\n'):
                    line = line.strip().lower()
                    if line:
                        all_subs.add(line)
                success_line(f"assetfinder: +{len(stdout.split())} subdomains")
        else:
            warn_line("assetfinder not installed")

        # crt.sh fallback (always run as backup)
        spinner = Spinner("Querying crt.sh...")
        spinner.start()
        try:
            url = f"https://crt.sh/?q=%25.{domain}&output=json"
            resp = requests.get(url, timeout=30, headers={'User-Agent': self.config.user_agent})
            if resp.status_code == 200:
                data = resp.json()
                for entry in data:
                    name_value = entry.get('name_value', '')
                    for name in name_value.split('\n'):
                        name = name.strip().lower()
                        if name.endswith(domain) and '*' not in name:
                            all_subs.add(name)
        except:
            pass
        spinner.stop()

        # Add main domain
        all_subs.add(domain)

        # Write results
        with open(output_file, 'w') as f:
            f.write('\n'.join(sorted(all_subs)))

        count = len(all_subs)
        if count > 0:
            stat_box("Total Subdomains", f"{count}", C.CG)
            return output_file

        error_line("Subdomain enumeration failed")
        return None

    def live_host_detection(self, subdomains_file: Path) -> Optional[Path]:
        """Step 2: Live Host Discovery — dnsx → httpx (with status/title/tech), fallback to Python probe"""
        step_header(2, "LIVE HOST DISCOVERY — dnsx → httpx")
        info_line("Resolving DNS and probing HTTP...")
        print()

        # First: dnsx resolution
        resolved_file = self.output.base_dir / "resolved.txt"
        spinner = Spinner("Running dnsx resolution...")
        spinner.start()
        success, _ = self.executor.dnsx_resolve(subdomains_file, resolved_file)
        spinner.stop()

        if not success or not resolved_file.exists():
            warn_line("dnsx failed, using subdomains directly")
            resolved_file = subdomains_file
        else:
            resolved_count = count_lines_file(resolved_file)
            success_line(f"dnsx resolved: {resolved_count} hosts")

        # Second: httpx with tech detection
        output_file = self.output.get_file("live_hosts")
        spinner = Spinner("Running httpx with tech detection...")
        spinner.start()
        success, _ = self.executor.httpx_live_check(resolved_file, output_file)
        spinner.stop()

        if success and output_file.exists():
            count = count_lines_file(output_file)
            if count > 0:
                stat_box("Live Hosts", f"{count} active", C.CG)
                return output_file
            else:
                warn_line("httpx found no live hosts")

        # Third: Python HTTP probe fallback (never called before - FIXED)
        warn_line("httpx failed, falling back to Python HTTP probe...")
        self._python_http_probe(resolved_file, output_file)

        if output_file.exists():
            count = count_lines_file(output_file)
            if count > 0:
                stat_box("Live Hosts (Python fallback)", f"{count} active", C.CG)
                return output_file

        error_line("Live host detection failed - all methods exhausted")
        return None

    def _python_http_probe(self, subdomains_file: Path, output_file: Path):
        """Python-based HTTP probe fallback"""
        with open(subdomains_file, 'r') as f:
            hosts = [line.strip() for line in f if line.strip()]

        info_line(f"Probing {len(hosts)} hosts with Python fallback...")

        live_hosts = []

        def check_host(host):
            for scheme in ['https', 'http']:
                try:
                    url = f"{scheme}://{host}"
                    resp = requests.get(
                        url,
                        timeout=5,
                        allow_redirects=True,
                        verify=False,
                        headers={'User-Agent': self.config.user_agent}
                    )
                    if resp.status_code < 500:
                        title = ""
                        try:
                            soup = BeautifulSoup(resp.text[:2000], 'html.parser')
                            title_tag = soup.find('title')
                            if title_tag:
                                title = title_tag.get_text(strip=True)[:100]
                        except:
                            pass
                        return f"{url} [{resp.status_code}] {title}"
                except:
                    continue
            return None

        with ThreadPoolExecutor(max_workers=30) as executor:
            futures = {executor.submit(check_host, host): host for host in hosts}

            for future in as_completed(futures):
                result = future.result()
                if result:
                    live_hosts.append(result)

        with open(output_file, 'w') as f:
            f.write('\n'.join(sorted(live_hosts)))

        self.logger.info(f"Python probe found {len(live_hosts)} live hosts")


class URLDiscovery:
    """URL discovery and classification modules matching /recon pipeline"""

    def __init__(self, config: Config, logger: Logger, executor: ToolExecutor, output: OutputManager):
        self.config = config
        self.logger = logger
        self.executor = executor
        self.output = output

    def harvest_urls(self, domain: str, live_hosts_file: Optional[Path] = None) -> Optional[Path]:
        """Step 3: URL Crawl — katana (active) + waybackurls + gau (historical)"""
        step_header(3, "URL CRAWL — katana + waybackurls + gau")
        info_line(f"Collecting URLs for {C.CO}{C.B}{domain}{C.R}...")
        print()

        output_file = self.output.get_file("urls")
        all_urls = set()

        # Method 1: katana active crawl (requires live hosts)
        if live_hosts_file and live_hosts_file.exists() and count_lines_file(live_hosts_file) > 0:
            if check_tool(self.config.tools.get("katana", "katana")):
                spinner = Spinner("Running katana active crawl (depth 3)...")
                spinner.start()
                success, stdout = self.executor.katana_crawl(live_hosts_file, output_file, depth=3)
                spinner.stop()
                if success and stdout:
                    for line in stdout.split('\n'):
                        line = line.strip()
                        if line:
                            all_urls.add(line)
                    success_line(f"katana: {len(stdout.split())} URLs")
            else:
                warn_line("katana not installed — skipping active crawl")
        else:
            warn_line("No live hosts for katana — skipping active crawl")

        # Method 2: waybackurls (historical)
        if check_tool(self.config.tools.get("waybackurls", "waybackurls")):
            spinner = Spinner("Running waybackurls...")
            spinner.start()
            success, stdout = self.executor.execute_tool("waybackurls", [domain], timeout=300)
            spinner.stop()
            if success and stdout:
                for line in stdout.split('\n'):
                    line = line.strip()
                    if line and domain in line:
                        all_urls.add(line)
                success_line(f"waybackurls: +{len(stdout.split())} URLs")
        else:
            warn_line("waybackurls not installed")

        # Method 3: gau (historical, with subs)
        if check_tool(self.config.tools.get("gau", "gau")):
            spinner = Spinner("Running gau...")
            spinner.start()
            success, stdout = self.executor.execute_tool(
                "gau", ["--subs", "--blacklist", "png,jpg,gif,css,ico,svg,woff,woff2,ttf,eot", domain],
                timeout=600
            )
            spinner.stop()
            if success and stdout:
                for line in stdout.split('\n'):
                    line = line.strip()
                    if line and domain in line:
                        all_urls.add(line)
                success_line(f"gau: +{len(stdout.split())} URLs")
        else:
            warn_line("gau not installed")

        # Deduplicate and write
        if all_urls:
            with open(output_file, 'w', encoding='utf-8') as f:
                f.write('\n'.join(sorted(all_urls)))
            deduplicate_file(output_file)
            count = count_lines_file(output_file)
            stat_box("Total URLs", f"{count}", C.CY)
            return output_file

        error_line("URL harvesting failed")
        return None

    def classify_urls(self, urls_file: Path) -> Dict[str, int]:
        """Step 4: Classify URLs by bug class using gf patterns + extra regex"""
        step_header(4, "URL CLASSIFICATION — gf patterns + regex")
        info_line("Classifying URLs by vulnerability type...")
        print()

        if not urls_file.exists() or count_lines_file(urls_file) == 0:
            warn_line("No URLs to classify")
            return {}

        counts = {}

        # gf patterns (9 bug classes)
        gf_patterns = [
            ("xss", "XSS"),
            ("ssrf", "SSRF"),
            ("idor", "IDOR"),
            ("sqli", "SQLi"),
            ("redirect", "Redirect"),
            ("lfi", "LFI"),
            ("rce", "RCE"),
            ("ssti", "SSTI"),
            ("interestingparams", "Interesting Params"),
        ]

        if check_tool(self.config.tools.get("gf", "gf")):
            for pattern_key, pattern_name in gf_patterns:
                output_file = self.output.get_file(pattern_key)
                spinner = Spinner(f"Running gf {pattern_key}...")
                spinner.start()
                success, stdout = self.executor.gf_patterns(urls_file, pattern_key, output_file)
                spinner.stop()
                if success:
                    count = count_lines_file(output_file)
                    counts[pattern_key] = count
                    info_line(f"gf {pattern_name}: {count} candidates")
                else:
                    counts[pattern_key] = 0
        else:
            warn_line("gf not installed — skipping gf classification")
            for pattern_key, _ in gf_patterns:
                counts[pattern_key] = 0

        # Extra regex patterns (not in gf)
        extra_patterns = {
            "redirect": r"(\?|&)(redirect|next|return|dest|destination|go|forward|target|redir|url|continue|returnTo|returnUrl|callback|out|link)=",
            "cors_jsonp": r"(\?|&)(callback|jsonp|cb|_callback)=",
            "host_header": r"/(forgot|reset|password|recovery)",
            "upload": r"/(upload|import|attach|file|document|image|avatar|profile)",
            "api_endpoints": r"/api/|/v\d+/|/graphql|/rest/|/gql",
            "auth_endpoints": r"/(login|logout|signin|signup|register|auth|oauth|sso|token|session)",
        }

        with open(urls_file, 'r', encoding='utf-8', errors='ignore') as f:
            all_urls = [line.strip() for line in f if line.strip()]

        for key, pattern in extra_patterns.items():
            output_file = self.output.get_file(key)
            matches = [u for u in all_urls if re.search(pattern, u, re.IGNORECASE)]
            if matches:
                with open(output_file, 'w') as f:
                    f.write('\n'.join(sorted(set(matches))))
            counts[key] = len(matches)
            if matches:
                info_line(f"Regex {key}: {len(matches)} candidates")

        # Admin panels - probe common paths from live hosts
        # This will be done in a separate step since it needs live hosts

        return counts

    def discover_admin_panels(self, live_hosts_file: Path) -> int:
        """Probe for admin panels on live hosts"""
        step_header(4, "ADMIN PANEL DISCOVERY")
        info_line("Probing common admin paths...")
        print()

        if not live_hosts_file.exists():
            return 0

        admin_paths = [
            "/admin", "/admin/", "/dashboard", "/wp-admin",
            "/jenkins", "/grafana", "/kibana", "/phpmyadmin", "/adminer"
        ]

        output_file = self.output.get_file("admin_panels")
        found = []

        with open(live_hosts_file, 'r') as f:
            hosts = [line.split()[0] for line in f if line.strip()]

        def check_admin(host):
            results = []
            for path in admin_paths:
                try:
                    url = f"{host}{path}"
                    resp = requests.get(url, timeout=5, verify=False, allow_redirects=True)
                    if resp.status_code not in [404, 0]:
                        results.append(f"{resp.status_code} {url}")
                except:
                    pass
            return results

        with ThreadPoolExecutor(max_workers=20) as executor:
            futures = [executor.submit(check_admin, h) for h in hosts]
            for future in as_completed(futures):
                try:
                    found.extend(future.result())
                except:
                    pass

        if found:
            with open(output_file, 'w') as f:
                f.write('\n'.join(found))

        count = len(found)
        stat_box("Admin Panels Found", f"{count}", C.C1 if count > 0 else C.CG)
        return count

    def js_discovery(self, urls_file: Path) -> Optional[Path]:
        """Extract JavaScript files from URLs"""
        step_header(5, "JS FILE DISCOVERY")
        info_line("Extracting JavaScript files...")
        print()

        output_file = self.output.get_file("js_files")

        if not urls_file.exists():
            warn_line("No URLs file")
            return None

        js_urls = set()
        try:
            with open(urls_file, 'r', encoding='utf-8', errors='ignore') as f:
                for line in f:
                    line = line.strip()
                    if '.js' in line.lower() or 'javascript' in line.lower():
                        js_urls.add(line)
        except:
            pass

        if js_urls:
            with open(output_file, 'w', encoding='utf-8') as f:
                f.write('\n'.join(sorted(js_urls)))

        count = len(js_urls)
        stat_box("JS Files Found", f"{count}", C.CY)
        return output_file


class SecretHunting:
    """Secret and API key discovery matching /recon pipeline"""

    def __init__(self, config: Config, logger: Logger, executor: ToolExecutor, output: OutputManager):
        self.config = config
        self.logger = logger
        self.executor = executor
        self.output = output

        # Quick regex patterns for JS files (from /recon skill)
        self.js_patterns = re.compile(
            r"(api_key|apikey|secret|password|token|access_key|aws_access|private_key|client_secret)"
            r"['\"]?\s*[:=]\s*['\"]?[A-Za-z0-9+/=_\-]{10,}",
            re.IGNORECASE
        )

    def hunt_secrets(self, js_files: Optional[Path], urls_file: Optional[Path]) -> Optional[Path]:
        """Step 6: JS Secret Scan — regex + trufflehog + secretfinder"""
        step_header(6, "JS SECRET SCAN — regex + trufflehog + secretfinder")
        info_line("Scanning JavaScript files for secrets...")
        print()

        js_file = self.output.get_file("js_files")
        js_secrets_file = self.output.get_file("js_secrets")
        trufflehog_file = self.output.get_file("trufflehog_js")
        secretfinder_file = self.output.get_file("secretfinder")

        if not js_file.exists() or count_lines_file(js_file) == 0:
            warn_line("No JS files to scan")
            # Create empty files
            for f in [js_secrets_file, trufflehog_file, secretfinder_file]:
                f.touch()
            return js_secrets_file

        # Read JS URLs (limit to 200 for regex, 100 for trufflehog, 50 for secretfinder)
        with open(js_file, 'r') as f:
            js_urls = [line.strip() for line in f if line.strip()]

        # 1. Quick regex scan (top 200)
        spinner = Spinner("Running regex scan on JS files...")
        spinner.start()
        regex_count = 0
        for js_url in js_urls[:200]:
            try:
                resp = requests.get(js_url, timeout=10, verify=False,
                                   headers={'User-Agent': self.config.user_agent})
                if resp.status_code == 200:
                    matches = self.js_patterns.findall(resp.text)
                    if matches:
                        with open(js_secrets_file, 'a') as f:
                            for m in matches:
                                f.write(f"{m} in {js_url}\n")
                        regex_count += len(matches)
            except:
                pass
        spinner.stop()

        if regex_count > 0:
            success_line(f"Regex scan: {regex_count} potential secrets")
        else:
            info_line("Regex scan: no matches")

        # 2. trufflehog (top 100)
        if check_tool(self.config.tools.get("trufflehog", "trufflehog")):
            spinner = Spinner("Running trufflehog on JS files...")
            spinner.start()
            th_count = 0
            for js_url in js_urls[:100]:
                try:
                    resp = requests.get(js_url, timeout=10, verify=False)
                    if resp.status_code == 200:
                        th_output = self.executor.trufflehog_scan(resp.text)
                        if th_output.strip():
                            with open(trufflehog_file, 'a') as f:
                                f.write(f"# {js_url}\n{th_output}\n")
                            th_count += 1
                except:
                    pass
            spinner.stop()
            if th_count > 0:
                success_line(f"trufflehog: {th_count} JS files with findings")
        else:
            warn_line("trufflehog not installed")
            trufflehog_file.touch()

        # 3. secretfinder (top 50)
        secretfinder_path = Path.home() / "tools" / "SecretFinder" / "SecretFinder.py"
        if secretfinder_path.exists():
            spinner = Spinner("Running SecretFinder...")
            spinner.start()
            sf_count = 0
            for js_url in js_urls[:50]:
                try:
                    success, stdout = self.executor.execute_tool(
                        "python3", [str(secretfinder_path), "-i", js_url, "-o", "cli"],
                        timeout=60
                    )
                    if success and stdout.strip():
                        with open(secretfinder_file, 'a') as f:
                            f.write(f"# {js_url}\n{stdout}\n")
                        sf_count += 1
                except:
                    pass
            spinner.stop()
            if sf_count > 0:
                success_line(f"SecretFinder: {sf_count} JS files with findings")
        else:
            info_line("SecretFinder not found at ~/tools/SecretFinder/SecretFinder.py")
            secretfinder_file.touch()

        total = regex_count
        stat_box("JS Secrets (regex)", f"{total} potential", C.C1 if total > 0 else C.CG)
        return js_secrets_file

class CloudVerification:
    """Automated Cloud Bucket Verification."""

    def __init__(self, logger: Logger):
        self.logger = logger

    def verify(self, urls_file: Path, output_file: Path):
        """Extract and verify cloud buckets."""
        if not urls_file.exists():
            return

        with open(urls_file, 'r', encoding='utf-8', errors='ignore') as f:
            data = f.read()

        # Regex for common cloud storage patterns
        patterns = [
            r'https?://[a-zA-Z0-9.-]+\.s3\.amazonaws\.com',
            r'https?://storage\.googleapis\.com/[a-zA-Z0-9.-]+',
            r'https?://[a-zA-Z0-9.-]+\.blob\.core\.windows\.net'
        ]

        buckets = set()
        for p in patterns:
            buckets.update(re.findall(p, data, re.IGNORECASE))

        if not buckets:
            return

        info_line(f"Verifying {len(buckets)} cloud buckets...")
        
        with open(output_file, 'w') as f:
            for b in buckets:
                try:
                    # Simple check
                    resp = requests.head(b, timeout=5, verify=False)
                    f.write(f"{b} [{resp.status_code}]\n")
                except:
                    f.write(f"{b} [Failed]\n")
class NucleiScanner:
    """Nuclei vulnerability scanning matching /recon pipeline"""

    def __init__(self, config: Config, logger: Logger, executor: ToolExecutor, output: OutputManager):
        self.config = config
        self.logger = logger
        self.executor = executor
        self.output = output
        self.nuclei_templates = os.path.expanduser("~/nuclei-templates")

    def detect_tech_and_scan(self, live_hosts_file: Path):
        """Parse tech detection and run tailored nuclei scans."""
        if not live_hosts_file.exists():
            return
            
        # Example tech mapping
        tech_map = {
            "wordpress": "technologies/wordpress",
            "laravel": "technologies/laravel",
            "nginx": "technologies/nginx",
            "apache": "technologies/apache",
            "jenkins": "technologies/jenkins",
            "nodejs": "technologies/nodejs",
            "spring": "technologies/spring-boot",
        }
        
        with open(live_hosts_file, 'r', encoding='utf-8', errors='ignore') as f:
            lines = f.readlines()
            
        detected_techs = set()
        for line in lines:
            match = re.findall(r'\[(.*?)\]', line)
            if len(match) > 1:
                # Assuming tech detection is often the last bracket
                techs = match[-1].split(',')
                for t in techs:
                    detected_techs.add(t.strip().lower())
        
        for tech in detected_techs:
            if tech in tech_map:
                info_line(f"Detected {tech}, running tailored scan...")
                self.executor.nuclei_scan(live_hosts_file, self.output.base_dir / f"nuclei-{tech}.txt", templates=os.path.join(self.nuclei_templates, tech_map[tech]))

    def run_scans(self, live_hosts_file: Path) -> Dict[str, int]:
        """Step 7: Run 4 nuclei scans"""
        step_header(7, "NUCLEI SCANS — CVE + Misconfig + Exposed + Full + Tech-Aware")
        info_line("Running nuclei vulnerability scans...")
        print()

        if not check_tool(self.config.tools.get("nuclei", "nuclei")):
            warn_line("nuclei not installed — skipping all scans")
            return {"full": 0, "cves": 0, "misconfig": 0, "exposed": 0}

        if not live_hosts_file.exists() or count_lines_file(live_hosts_file) == 0:
            warn_line("No live hosts for nuclei")
            return {"full": 0, "cves": 0, "misconfig": 0, "exposed": 0}

        results = {}

        # 1. Full severity scan (critical, high, medium)
        spinner = Spinner("Nuclei full scan (critical,high,medium)...")
        spinner.start()
        success, _ = self.executor.nuclei_scan(
            live_hosts_file,
            self.output.get_file("nuclei"),
            templates=self.nuclei_templates,
            severity="critical,high,medium"
        )
        spinner.stop()
        full_count = count_lines_file(self.output.get_file("nuclei"))
        results["full"] = full_count
        
        # 2. Context-Aware Scan
        self.detect_tech_and_scan(live_hosts_file)
        
        return results
        stat_box("Nuclei Full", f"{full_count} findings", C.C1 if full_count > 0 else C.CG)

        # 2. CVE-focused scan
        spinner = Spinner("Nuclei CVE scan (critical,high)...")
        spinner.start()
        success, _ = self.executor.nuclei_scan(
            live_hosts_file,
            self.output.get_file("nuclei_cves"),
            templates=os.path.join(self.nuclei_templates, "cves"),
            severity="critical,high"
        )
        spinner.stop()
        cve_count = count_lines_file(self.output.get_file("nuclei_cves"))
        results["cves"] = cve_count
        stat_box("Nuclei CVEs", f"{cve_count} findings", C.C1 if cve_count > 0 else C.CG)

        # 3. Misconfiguration scan
        spinner = Spinner("Nuclei misconfiguration scan...")
        spinner.start()
        success, _ = self.executor.nuclei_scan(
            live_hosts_file,
            self.output.get_file("nuclei_misconfig"),
            templates=os.path.join(self.nuclei_templates, "misconfiguration")
        )
        spinner.stop()
        mis_count = count_lines_file(self.output.get_file("nuclei_misconfig"))
        results["misconfig"] = mis_count
        stat_box("Nuclei Misconfig", f"{mis_count} findings", C.C1 if mis_count > 0 else C.CG)

        # 4. Exposed panels/services
        spinner = Spinner("Nuclei exposed panels/services scan...")
        spinner.start()
        success, _ = self.executor.nuclei_scan(
            live_hosts_file,
            self.output.get_file("nuclei_exposed"),
            templates=os.path.join(self.nuclei_templates, "exposed-panels")
        )
        # Also scan exposed-services
        success2, _ = self.executor.nuclei_scan(
            live_hosts_file,
            self.output.get_file("nuclei_exposed"),
            templates=os.path.join(self.nuclei_templates, "exposed-services")
        )
        spinner.stop()
        exp_count = count_lines_file(self.output.get_file("nuclei_exposed"))
        results["exposed"] = exp_count
        stat_box("Nuclei Exposed", f"{exp_count} findings", C.C1 if exp_count > 0 else C.CG)

        return results


class TakeoverChecker:
    """Subdomain takeover detection via subzy"""

    def __init__(self, config: Config, logger: Logger, executor: ToolExecutor, output: OutputManager):
        self.config = config
        self.logger = logger
        self.executor = executor
        self.output = output

    def check_takeover(self, subdomains_file: Path) -> int:
        """Step 8: Subdomain takeover check"""
        step_header(8, "SUBDOMAIN TAKEOVER — subzy")
        info_line("Checking for subdomain takeover vulnerabilities...")
        print()

        if not check_tool(self.config.tools.get("subzy", "subzy")):
            warn_line("subzy not installed")
            return 0

        if not subdomains_file.exists():
            warn_line("No subdomains file")
            return 0

        output_file = self.output.get_file("subzy")
        spinner = Spinner("Running subzy takeover check...")
        spinner.start()
        success, _ = self.executor.subzy_takeover(subdomains_file, output_file)
        spinner.stop()

        if success and output_file.exists():
            # Count vulnerable
            takeover_count = 0
            try:
                with open(output_file, 'r') as f:
                    for line in f:
                        if "VULNERABLE" in line.upper() or "TAKEOVER" in line.upper():
                            takeover_count += 1
            except:
                pass

            if takeover_count > 0:
                stat_box("Takeover Candidates", f"{takeover_count} VULNERABLE!", C.C1)
            else:
                stat_box("Takeover Candidates", "None", C.CG)

            return takeover_count

        return 0


class SourceLeakChecker:
    """Source leak quick wins - high value forgotten files"""

    def __init__(self, config: Config, logger: Logger, output: OutputManager):
        self.config = config
        self.logger = logger
        self.output = output

        # High-value paths from /recon skill
        self.leak_paths = [
            "/.env", "/.env.production", "/.env.local", "/.git/HEAD",
            "/swagger.json", "/api/swagger.json", "/openapi.json", "/api-docs",
            "/v1/swagger.json", "/v2/swagger.json", "/api/v1/swagger.json",
            "/.git/config", "/package.json", "/composer.json",
            "/actuator", "/actuator/env", "/actuator/heapdump",
            "/telescope", "/horizon", "/laravel-filemanager",
            "/build-info.json", "/info.json", "/version.json",
            "/.DS_Store", "/crossdomain.xml", "/clientaccesspolicy.xml",
        ]

    def check_leaks(self, domain: str) -> int:
        """Step 9: Source leak quick wins"""
        step_header(9, "SOURCE LEAK QUICK WINS — 30-second Critical checks")
        info_line(f"Checking high-value forgotten files on {C.CO}{C.B}{domain}{C.R}...")
        print()

        output_file = self.output.get_file("source_leaks")
        leak_count = 0

        for path in self.leak_paths:
            url = f"https://{domain}{path}"
            try:
                resp = requests.get(url, timeout=5, verify=False,
                                   headers={'User-Agent': self.config.user_agent},
                                   allow_redirects=True)
                if resp.status_code == 200:
                    size = len(resp.content)
                    leak_count += 1
                    with open(output_file, 'a') as f:
                        f.write(f"[+] HIT 200 ({size} bytes): {url}\n")
                    success_line(f"HIT: {url} ({size} bytes)")
            except:
                pass

        # Next.js build ID
        try:
            resp = requests.get(f"https://{domain}/", timeout=5, verify=False)
            if resp.status_code == 200:
                match = re.search(r'"buildId":"([^"]+)"', resp.text)
                if match:
                    build_id = match.group(1)
                    leak_count += 1
                    with open(output_file, 'a') as f:
                        f.write(f"[+] Next.js Build ID: {build_id}\n")
                    success_line(f"Next.js Build ID: {build_id}")
        except:
            pass

        # Source maps from main JS
        try:
            resp = requests.get(f"https://{domain}/", timeout=5, verify=False)
            if resp.status_code == 200:
                js_matches = re.findall(r'src="(/[^"]*\.js)"', resp.text)
                for js_path in js_matches[:10]:
                    js_url = f"https://{domain}{js_path}"
                    try:
                        js_resp = requests.get(js_url, timeout=5, verify=False)
                        if js_resp.status_code == 200:
                            map_match = re.search(r'sourceMappingURL=(\S+)', js_resp.text)
                            if map_match:
                                map_url = map_match.group(1)
                                if not map_url.startswith('http'):
                                    map_url = f"https://{domain}{js_path}.map"
                                else:
                                    map_url = map_url
                                leak_count += 1
                                with open(output_file, 'a') as f:
                                    f.write(f"[+] Source map: {map_url}\n")
                                success_line(f"Source map: {map_url}")
                    except:
                        pass
        except:
            pass

        stat_box("Source Leaks Found", f"{leak_count}", C.C1 if leak_count > 0 else C.CG)
        return leak_count


class DNSTLSChecker:
    """DNS and TLS security checks"""

    def __init__(self, config: Config, logger: Logger, output: OutputManager):
        self.config = config
        self.logger = logger
        self.output = output

    def run_checks(self, domain: str) -> int:
        """Step 10: DNS & TLS checks"""
        step_header(10, "DNS & TLS CHECKS — SPF/DMARC/AXFR/HSTS")
        info_line(f"Checking DNS/TLS security for {C.CO}{C.B}{domain}{C.R}...")
        print()

        output_file = self.output.get_file("dns_issues")
        issue_count = 0

        # SPF check
        spinner = Spinner("Checking SPF record...")
        spinner.start()
        try:
            spf_records = []
            result = run_command(f"dig TXT {domain} +short", timeout=10)
            for line in result[0].split('\n'):
                if "v=spf1" in line:
                    spf_records.append(line.strip())

            with open(self.output.get_file("spf"), 'w') as f:
                f.write('\n'.join(spf_records))

            for rec in spf_records:
                with open(output_file, 'a') as f:
                    f.write(f"SPF: {rec}\n")
                if "+all" in rec:
                    issue_count += 1
                    with open(output_file, 'a') as f:
                        f.write("[CRITICAL] SPF allows +all — email spoofing possible!\n")
                    error_line("SPF allows +all — email spoofing!")
        except:
            pass
        spinner.stop()

        # DMARC check
        spinner = Spinner("Checking DMARC record...")
        spinner.start()
        try:
            dmarc_records = []
            result = run_command(f"dig TXT _dmarc.{domain} +short", timeout=10)
            for line in result[0].split('\n'):
                if "v=DMARC1" in line or "dmarc" in line.lower():
                    dmarc_records.append(line.strip())

            with open(self.output.get_file("dmarc"), 'w') as f:
                f.write('\n'.join(dmarc_records))

            if not dmarc_records:
                issue_count += 1
                with open(output_file, 'a') as f:
                    f.write("[!] MISSING DMARC record\n")
                warn_line("MISSING DMARC record")
            else:
                for rec in dmarc_records:
                    with open(output_file, 'a') as f:
                        f.write(f"DMARC: {rec}\n")
                    if "p=none" in rec:
                        issue_count += 1
                        with open(output_file, 'a') as f:
                            f.write("[HIGH] DMARC p=none — no enforcement\n")
                        warn_line("DMARC p=none — no enforcement")
        except:
            pass
        spinner.stop()

        # Zone transfer (AXFR)
        spinner = Spinner("Attempting zone transfer (AXFR)...")
        spinner.start()
        try:
            ns_result = run_command(f"dig NS {domain} +short", timeout=10)
            nameservers = [ns.strip().rstrip('.') for ns in ns_result[0].split('\n') if ns.strip()]

            for ns in nameservers:
                axfr_result = run_command(f"dig AXFR {domain} @{ns}", timeout=15)
                output = axfr_result[0]
                # Filter out comments and empty lines
                axfr_lines = [l for l in output.split('\n') if l.strip() and not l.startswith(';')]
                if len(axfr_lines) > 5:  # Successful AXFR typically returns many records
                    issue_count += 1
                    with open(self.output.get_file("axfr"), 'w') as f:
                        f.write(output)
                    with open(output_file, 'a') as f:
                        f.write(f"[CRITICAL] AXFR SUCCESS via {ns}\n")
                    error_line(f"AXFR SUCCESS via {ns}!")
                    break
        except:
            pass
        spinner.stop()

        # HSTS check
        spinner = Spinner("Checking HSTS...")
        spinner.start()
        try:
            result = run_command(f"curl -sI https://{domain}/", timeout=10)
            hsts = [l for l in result[0].split('\n') if "strict-transport-security" in l.lower()]
            if not hsts:
                issue_count += 1
                with open(output_file, 'a') as f:
                    f.write("[!] MISSING HSTS header\n")
                warn_line("MISSING HSTS header")
            else:
                success_line(f"HSTS present: {hsts[0].strip()}")
        except:
            pass
        spinner.stop()

        stat_box("DNS/TLS Issues", f"{issue_count}", C.C1 if issue_count > 0 else C.CG)
        return issue_count


class ReportGenerator:
    """Generate HTML reports matching /recon pipeline"""

    def __init__(self, output: OutputManager):
        self.output = output

    def generate_html_report(self, domain: str,
                              nuclei_results: Dict[str, int],
                              class_counts: Dict[str, int],
                              admin_count: int,
                              js_secret_count: int,
                              takeover_count: int,
                              leak_count: int,
                              dns_issue_count: int) -> Optional[Path]:
        """Step 11: Generate HTML report"""
        step_header(11, "HTML REPORT GENERATION")
        info_line(f"Generating report for {C.CO}{C.B}{domain}{C.R}...")
        print()

        report_file = self.output.get_file("report")

        data = {
            "domain": domain,
            "timestamp": datetime.datetime.now().isoformat(),
            "subdomains": count_lines_file(self.output.get_file("subdomains")),
            "live_hosts": count_lines_file(self.output.get_file("live_hosts")),
            "urls": count_lines_file(self.output.get_file("urls")),
            "js_files": count_lines_file(self.output.get_file("js_files")),
            "admin_panels": admin_count,
            "js_secrets": js_secret_count,
            "takeover": takeover_count,
            "source_leaks": leak_count,
            "dns_issues": dns_issue_count,
            "nuclei_full": nuclei_results.get("full", 0),
            "nuclei_cves": nuclei_results.get("cves", 0),
            "nuclei_misconfig": nuclei_results.get("misconfig", 0),
            "nuclei_exposed": nuclei_results.get("exposed", 0),
            "class_counts": class_counts,
        }

        html = self._build_html(data)

        with open(report_file, 'w', encoding='utf-8') as f:
            f.write(html)

        success_line(f"Report saved: {C.CO}{C.B}{report_file}{C.R}")
        return report_file

    def _build_html(self, data: Dict) -> str:
        """Build comprehensive HTML report"""
        cc = data["class_counts"]
        return f"""<!DOCTYPE html>
<html>
<head>
    <title>LostFuzzer Report - {data['domain']}</title>
    <style>
        body {{ font-family: monospace; background: #0a0a0a; color: #00ff00; padding: 20px; }}
        .banner {{ text-align: center; color: #ff0000; }}
        .section {{ border: 1px solid #00ff00; margin: 20px 0; padding: 15px; }}
        .stat {{ margin: 10px 0; }}
        .vuln {{ color: #ff0000; }}
        .high {{ color: #ff8800; }}
        .clean {{ color: #00ff00; }}
        table {{ width: 100%; border-collapse: collapse; }}
        th, td {{ padding: 8px; border: 1px solid #00ff00; text-align: left; }}
        th {{ background: #003300; }}
    </style>
</head>
<body>
    <div class="banner">
        <pre>
  ██╗      ██████╗ ███████╗████████╗
  ██║     ██╔═══██╗██╔════╝╚══██╔══╝
  ██║     ██║   ██║███████╗   ██║
  ██║     ██║   ██║╚════██║   ██║
  ███████╗╚██████╔╝███████║   ██║
  ╚══════╝ ╚═════╝ ╚══════╝   ╚═╝
        </pre>
        <h2>LostFuzzer DAST Report — recon Pipeline</h2>
    </div>

    <div class="section">
        <h3>Target: {data['domain']}</h3>
        <p>Scan Date: {data['timestamp']}</p>
    </div>

    <div class="section">
        <h3>Reconnaissance Summary</h3>
        <div class="stat">Subdomains Found: {data['subdomains']}</div>
        <div class="stat">Live Hosts: {data['live_hosts']}</div>
        <div class="stat">URLs Collected: {data['urls']}</div>
        <div class="stat">JS Files: {data['js_files']}</div>
        <div class="stat">Admin Panels: {data['admin_panels']}</div>
    </div>

    <div class="section">
        <h3>URL Classification (gf + regex)</h3>
        <table>
            <tr><th>Category</th><th>Candidates</th></tr>
            <tr><td>XSS</td><td class="{'vuln' if cc.get('xss',0)>0 else 'clean'}">{cc.get('xss',0)}</td></tr>
            <tr><td>SSRF</td><td class="{'vuln' if cc.get('ssrf',0)>0 else 'clean'}">{cc.get('ssrf',0)}</td></tr>
            <tr><td>IDOR</td><td class="{'vuln' if cc.get('idor',0)>0 else 'clean'}">{cc.get('idor',0)}</td></tr>
            <tr><td>SQLi</td><td class="{'vuln' if cc.get('sqli',0)>0 else 'clean'}">{cc.get('sqli',0)}</td></tr>
            <tr><td>Redirect</td><td class="{'vuln' if cc.get('redirect',0)>0 else 'clean'}">{cc.get('redirect',0)}</td></tr>
            <tr><td>LFI</td><td class="{'vuln' if cc.get('lfi',0)>0 else 'clean'}">{cc.get('lfi',0)}</td></tr>
            <tr><td>RCE</td><td class="{'vuln' if cc.get('rce',0)>0 else 'clean'}">{cc.get('rce',0)}</td></tr>
            <tr><td>SSTI</td><td class="{'vuln' if cc.get('ssti',0)>0 else 'clean'}">{cc.get('ssti',0)}</td></tr>
            <tr><td>Interesting Params</td><td>{cc.get('interesting',0)}</td></tr>
            <tr><td>CORS/JSONP</td><td>{cc.get('cors_jsonp',0)}</td></tr>
            <tr><td>Host Header</td><td>{cc.get('host_header',0)}</td></tr>
            <tr><td>Upload</td><td>{cc.get('upload',0)}</td></tr>
            <tr><td>API Endpoints</td><td>{cc.get('api_endpoints',0)}</td></tr>
            <tr><td>Auth Endpoints</td><td>{cc.get('auth_endpoints',0)}</td></tr>
        </table>
    </div>

    <div class="section">
        <h3>Nuclei Scans</h3>
        <div class="stat {'vuln' if data['nuclei_full']>0 else 'clean'}">Full (crit/high/med): {data['nuclei_full']}</div>
        <div class="stat {'vuln' if data['nuclei_cves']>0 else 'clean'}">CVEs (crit/high): {data['nuclei_cves']}</div>
        <div class="stat {'vuln' if data['nuclei_misconfig']>0 else 'clean'}">Misconfigurations: {data['nuclei_misconfig']}</div>
        <div class="stat {'vuln' if data['nuclei_exposed']>0 else 'clean'}">Exposed Panels/Services: {data['nuclei_exposed']}</div>
    </div>

    <div class="section">
        <h3>Security Checks</h3>
        <div class="stat {'vuln' if data['js_secrets']>0 else 'clean'}>JS Secrets (regex): {data['js_secrets']}</div>
        <div class="stat {'vuln' if data['takeover']>0 else 'clean'}>Subdomain Takeover: {data['takeover']}</div>
        <div class="stat {'vuln' if data['source_leaks']>0 else 'clean'}>Source Leaks: {data['source_leaks']}</div>
        <div class="stat {'vuln' if data['dns_issues']>0 else 'clean'}>DNS/TLS Issues: {data['dns_issues']}</div>
    </div>

    <footer>
        <p>Generated by LostTools v3.0 - KaisarYetiandi</p>
    </footer>
</body>
</html>"""

# ============================================================================
# MAIN FRAMEWORK - SEQUENTIAL PIPELINE (MATCHES /recon EXACTLY)
# ============================================================================
class LostFuzzer:
    """
    Main LostFuzzer Framework - recon Pipeline

    SEQUENTIAL FLOW (11 steps):
    1. Subdomain Enumeration (Chaos + subfinder + assetfinder)
    2. Live Host Detection (dnsx → httpx)
    3. URL Crawl (katana + waybackurls + gau)
    4. URL Classification (gf patterns + regex) + Admin Panels
    5. JS File Discovery
    6. JS Secret Scan (regex + trufflehog + secretfinder)
    7. Nuclei Scans (Full + CVE + Misconfig + Exposed)
    8. Subdomain Takeover (subzy)
    9. Source Leak Quick Wins
    10. DNS & TLS Checks
    11. HTML Report Generation
    """

    def __init__(self, bot=None):
        self.config = Config()
        self.logger = Logger()
        self.executor = ToolExecutor(self.config, self.logger)
        self.output = None
        self.recon = None
        self.url_discovery = None
        self.secret_hunt = None
        self.nuclei_scanner = None
        self.takeover_checker = None
        self.source_leak_checker = None
        self.dns_tls_checker = None
        self.report_gen = None
        self.bot = bot # Telegram bot reference

    def initialize(self) -> bool:
        """Initialize framework"""
        self.config.load_from_file(self.config.config_file)
        self.config.detect_tools()

        # Check tools
        tools_status = {
            "subfinder": check_tool(self.config.tools.get("subfinder", "subfinder")),
            "assetfinder": check_tool(self.config.tools.get("assetfinder", "assetfinder")),
            "dnsx": check_tool(self.config.tools.get("dnsx", "dnsx")),
            "httpx": check_tool(self.config.tools.get("httpx", "httpx")),
            "katana": check_tool(self.config.tools.get("katana", "katana")),
            "gau": check_tool(self.config.tools.get("gau", "gau")),
            "waybackurls": check_tool(self.config.tools.get("waybackurls", "waybackurls")),
            "gf": check_tool(self.config.tools.get("gf", "gf")),
            "nuclei": check_tool(self.config.tools.get("nuclei", "nuclei")),
            "subzy": check_tool(self.config.tools.get("subzy", "subzy")),
            "trufflehog": check_tool(self.config.tools.get("trufflehog", "trufflehog")),
        }

        print()
        print(center_text(f"{C.CM}{C.B}✦  ENVIRONMENT CHECK  ✦{C.R}"))
        print()

        for tool, available in tools_status.items():
            if available:
                print(f"     {C.CG}{C.B}✔{C.R}  {C.CW}{tool:<20}{C.R}  {C.CG}{C.B}ready{C.R}")
            else:
                print(f"     {C.CO}{C.B}⚠{C.R}  {C.CW}{tool:<20}{C.R}  {C.CO}{C.B}fallback mode{C.R}")

        # Chaos API key
        if not self.config.chaos_api_key:
            print(f"     [!] Chaos API Key not set.")
            key = input("     [*] Enter Chaos API Key (or press Enter to skip): ").strip()
            if key:
                self.config.chaos_api_key = key
                self.config.save_to_file(self.config.config_file)
                print(f"     [+] Key saved to {self.config.config_file}")
            else:
                print(f"     [-] Skipping Chaos API")
        else:
            print(f"     [+] Chaos API Key loaded.")

        # SecretFinder
        sf_path = Path.home() / "tools" / "SecretFinder" / "SecretFinder.py"
        if sf_path.exists():
            print(f"     {C.CG}{C.B}✔{C.R}  {C.CW}{'SecretFinder':<20}{C.R}  {C.CG}{C.B}found{C.R}")
        else:
            print(f"     {C.CO}{C.B}⚠{C.R}  {C.CW}{'SecretFinder':<20}{C.R}  {C.CO}{C.B}not found{C.R}")

        print()
        return True

    def setup_target(self, target: str):
        """Setup target domain"""
        target = target.strip()
        target = re.sub(r'^https?://', '', target)
        target = re.sub(r'/[^\s]*$', '', target)
        target = target.rstrip('/')

        self.config.target = target
        self.output = OutputManager(Path(self.config.output_dir), target)

        self.recon = Reconnaissance(self.config, self.logger, self.executor, self.output)
        self.url_discovery = URLDiscovery(self.config, self.logger, self.executor, self.output)
        self.secret_hunt = SecretHunting(self.config, self.logger, self.executor, self.output)
        self.nuclei_scanner = NucleiScanner(self.config, self.logger, self.executor, self.output)
        self.takeover_checker = TakeoverChecker(self.config, self.logger, self.executor, self.output)
        self.source_leak_checker = SourceLeakChecker(self.config, self.logger, self.output)
        self.dns_tls_checker = DNSTLSChecker(self.config, self.logger, self.output)
        self.cloud_verifier = CloudVerification(self.logger)
        self.report_gen = ReportGenerator(self.output)

    def run_full_scan(self, target: str):
        """
        FULL SEQUENTIAL SCAN PIPELINE — Matches /recon exactly

        11 Steps: Subdomain → Live → URL → Classify → JS → Secrets → Nuclei
        → Takeover → Source Leaks → DNS/TLS → Report
        """
        show_banner()
        show_profile()

        print()
        print(center_text(f"{C.CB}{C.B}Tool    {C.CG2}:  {C.CW}LostFuzzer — recon Pipeline{C.R}"))
        print(center_text(f"{C.CB}{C.B}Author  {C.CG2}:  {C.CO}{C.B}KaisarYetiandi{C.R}"))
        print(center_text(f"{C.CB}{C.B}Engine  {C.CG2}:  {C.CY}subfinder·dnsx·httpx·katana·gau·gf·nuclei·subzy{C.R}"))
        print()

        self.setup_target(target)

        print()
        print(center_text(f"{C.CM}{C.B}✦  SCAN PIPELINE (11 STEPS)  ✦{C.R}"))
        print()

        # Pipeline results storage
        subdomains_file = None
        live_hosts_file = None
        urls_file = None
        class_counts = {}
        admin_count = 0
        js_secret_count = 0
        nuclei_results = {}
        takeover_count = 0
        leak_count = 0
        dns_issue_count = 0

        # =====================================================================
        # STEP 1: SUBDOMAIN ENUMERATION
        # =====================================================================
        subdomains_file = self.recon.subdomain_enumeration(target)
        if not subdomains_file:
            error_line("Critical: Subdomain enumeration failed. Cannot continue.")
            return

        # =====================================================================
        # STEP 2: LIVE HOST DETECTION (dnsx → httpx)
        # =====================================================================
        live_hosts_file = self.recon.live_host_detection(subdomains_file)
        if not live_hosts_file:
            error_line("Critical: No live hosts detected. Cannot continue.")
            return

        # =====================================================================
        # STEP 3: URL CRAWL (katana + waybackurls + gau)
        # =====================================================================
        urls_file = self.url_discovery.harvest_urls(target, live_hosts_file)
        if not urls_file:
            warn_line("Warning: URL harvesting produced limited results. Continuing...")
            urls_file = self.output.get_file("urls")
            urls_file.touch()

        # =====================================================================
        # STEP 4: URL CLASSIFICATION (gf + regex) + ADMIN PANELS
        # =====================================================================
        class_counts = self.url_discovery.classify_urls(urls_file)
        admin_count = self.url_discovery.discover_admin_panels(live_hosts_file)

        # =====================================================================
        # STEP 5: JS FILE DISCOVERY
        # =====================================================================
        self.url_discovery.js_discovery(urls_file)

        # =====================================================================
        # STEP 6: JS SECRET SCAN (regex + trufflehog + secretfinder)
        # =====================================================================
        js_file = self.output.get_file("js_files")
        js_secret_count = count_lines_file(self.output.get_file("js_secrets"))
        self.secret_hunt.hunt_secrets(js_file, urls_file)
        js_secret_count = count_lines_file(self.output.get_file("js_secrets"))

        # =====================================================================
        # STEP 7: NUCLEI SCANS (4 types)
        # =====================================================================
        # WAF check & Adjust speed
        waf = self.executor.check_waf(f"https://{target}")
        self.executor.adjust_rate_limit(waf is not None)
        
        nuclei_results = self.nuclei_scanner.run_scans(live_hosts_file)

        # =====================================================================
        # STEP 8: SUBDOMAIN TAKEOVER (subzy)
        # =====================================================================
        takeover_count = self.takeover_checker.check_takeover(subdomains_file)

        # =====================================================================
        # STEP 9: SOURCE LEAK QUICK WINS
        # =====================================================================
        leak_count = self.source_leak_checker.check_leaks(target)
        
        # =====================================================================
        # STEP 9b: CLOUD BUCKET VERIFICATION
        # =====================================================================
        self.cloud_verifier.verify(urls_file, self.output.get_file("cloud_buckets"))

        # =====================================================================
        # STEP 10: DNS & TLS CHECKS
        # =====================================================================
        dns_issue_count = self.dns_tls_checker.run_checks(target)

        # =====================================================================
        # STEP 11: REPORT GENERATION
        # =====================================================================
        self.report_gen.generate_html_report(
            target, nuclei_results, class_counts, admin_count,
            js_secret_count, takeover_count, leak_count, dns_issue_count
        )
        
        # Summary
        self.generate_scan_summary(target, nuclei_results, class_counts, admin_count, js_secret_count, takeover_count, leak_count, dns_issue_count)

    def generate_scan_summary(self, target, nuclei_results, class_counts, admin_count, js_secret_count, takeover_count, leak_count, dns_issue_count):
        summary_lines = []
        summary_lines.append(f"[*] SCAN SUMMARY: {target}")
        summary_lines.append(f"[*] Subdomains: {count_lines_file(self.output.get_file('subdomains'))}")
        summary_lines.append(f"[*] Live Hosts: {count_lines_file(self.output.get_file('live_hosts'))}")
        summary_lines.append(f"[*] URLs Found: {count_lines_file(self.output.get_file('urls'))}")
        
        findings = []
        # Nuclei findings
        if nuclei_results.get("full", 0) > 0:
            findings.append(f"[!] Nuclei ({nuclei_results['full']} findings):")
            try:
                with open(self.output.get_file('nuclei'), 'r') as f:
                    for line in f.readlines()[:5]: findings.append(f"    - {line.strip()}")
            except: pass
        
        # XSS
        xss_file = self.output.get_file('xss')
        if xss_file.exists() and count_lines_file(xss_file) > 0:
            findings.append(f"[!] XSS Candidates:")
            try:
                with open(xss_file, 'r') as f:
                    for line in f.readlines()[:5]: findings.append(f"    - {line.strip()}")
            except: pass
        
        # Admin
        admin_file = self.output.get_file('admin_panels')
        if admin_file.exists() and count_lines_file(admin_file) > 0:
            findings.append(f"[!] Admin Panels:")
            try:
                with open(admin_file, 'r') as f:
                    for line in f.readlines()[:5]: findings.append(f"    - {line.strip()}")
            except: pass

        if findings:
            summary_lines.append("\n[*] FINDINGS (Preview):")
            summary_lines.extend(findings)
        else:
            summary_lines.append("\n[*] No major findings.")

        summary_text = "\n".join(summary_lines)
        print(f"\n{summary_text}")
        if global_bot:
            global_bot.send_msg(f"```\n{summary_text}\n```")

    def interactive_menu(self):
        """Interactive menu - matches /recon pipeline steps"""
        while True:
            clear_screen()
            show_banner()
            show_profile()

            print()
            print(center_text(f"{C.CM}{C.B}✦  MAIN MENU  ✦{C.R}"))
            print()

            menu = [
                (1, "Full Auto Scan (11 steps)", "Complete recon pipeline"),
                (2, "Subdomain Enum", "Chaos + subfinder + assetfinder"),
                (3, "Live Host Detection", "dnsx → httpx (status/title/tech)"),
                (4, "URL Crawl", "katana + waybackurls + gau"),
                (5, "URL Classification", "gf patterns + regex + admin panels"),
                (6, "JS File Discovery", "Extract .js files from URLs"),
                (7, "JS Secret Scan", "regex + trufflehog + secretfinder"),
                (8, "Nuclei Scans (4 types)", "Full + CVE + Misconfig + Exposed"),
                (9, "Subdomain Takeover", "subzy check"),
                (10, "Source Leak Checks", "30-sec Critical wins"),
                (11, "DNS/TLS Checks", "SPF/DMARC/AXFR/HSTS"),
                (12, "Generate Report", "HTML report"),
                (13, "Telegram Bot", "Start Bot mode"),
                (14, "Update Tools", "Update ProjectDiscovery tools + templates"),
                (15, "Exit", "Exit Lost"),
            ]

            for num, name, desc in menu:
                print(f"  [{num:2d}] {name:<25} {desc}")

            print()
            choice = input("  > Select option: ").strip()

            if choice == "15":
                print()
                success_line("Goodbye! Stay secure.")
                break
            elif choice == "14":
                update_projectdiscovery_tools()
                input(f"\n  {C.CY}Press Enter to continue...{C.R}")
            elif choice == "13":
                token = input("Enter Telegram Token: ").strip()
                chat_id = input("Enter Chat ID: ").strip()
                bot = TelegramController(token, chat_id, self)
                global_bot = bot
                bot.start_polling()
                break
            elif choice == "1":
                target = input(f"  {C.CB}{C.B}❯{C.R} {C.CW}Enter target domain: {C.R}").strip()
                if target:
                    self.run_full_scan(target)
                else:
                    error_line("Target cannot be empty")
                input(f"\n  {C.CY}Press Enter to continue...{C.R}")
            elif choice in [str(i) for i in range(2, 13)]:
                target = input(f"  {C.CB}{C.B}❯{C.R} {C.CW}Enter target domain: {C.R}").strip()
                if target:
                    self.setup_target(target)

                    if choice == "2":
                        self.recon.subdomain_enumeration(target)
                    elif choice == "3":
                        subdomains = self.output.get_file("subdomains")
                        if subdomains.exists():
                            self.recon.live_host_detection(subdomains)
                        else:
                            error_line("Run subdomain enumeration first")
                    elif choice == "4":
                        live_hosts = self.output.get_file("live_hosts")
                        self.url_discovery.harvest_urls(target, live_hosts if live_hosts.exists() else None)
                    elif choice == "5":
                        urls = self.output.get_file("urls")
                        live_hosts = self.output.get_file("live_hosts")
                        if urls.exists():
                            self.url_discovery.classify_urls(urls)
                            self.url_discovery.discover_admin_panels(live_hosts)
                        else:
                            error_line("Run URL crawl first")
                    elif choice == "6":
                        urls = self.output.get_file("urls")
                        if urls.exists():
                            self.url_discovery.js_discovery(urls)
                        else:
                            error_line("Run URL crawl first")
                    elif choice == "7":
                        js = self.output.get_file("js_files")
                        urls = self.output.get_file("urls")
                        self.secret_hunt.hunt_secrets(js if js.exists() else None,
                                                       urls if urls.exists() else None)
                    elif choice == "8":
                        live_hosts = self.output.get_file("live_hosts")
                        if live_hosts.exists():
                            self.nuclei_scanner.run_scans(live_hosts)
                        else:
                            error_line("Run live host detection first")
                    elif choice == "9":
                        subdomains = self.output.get_file("subdomains")
                        if subdomains.exists():
                            self.takeover_checker.check_takeover(subdomains)
                        else:
                            error_line("Run subdomain enumeration first")
                    elif choice == "10":
                        self.source_leak_checker.check_leaks(target)
                    elif choice == "11":
                        self.dns_tls_checker.run_checks(target)
                    elif choice == "12":
                        # Need all data for report
                        nuclei_results = {"full": 0, "cves": 0, "misconfig": 0, "exposed": 0}
                        class_counts = {}
                        for key in ["xss","ssrf","idor","sqli","redirect","lfi","rce","ssti","interesting",
                                   "cors_jsonp","host_header","upload","api_endpoints","auth_endpoints"]:
                            f = self.output.get_file(key)
                            class_counts[key] = count_lines_file(f) if f.exists() else 0
                        admin_count = count_lines_file(self.output.get_file("admin_panels"))
                        js_secret_count = count_lines_file(self.output.get_file("js_secrets"))
                        takeover_count = 0
                        leak_count = count_lines_file(self.output.get_file("source_leaks"))
                        dns_issue_count = count_lines_file(self.output.get_file("dns_issues"))
                        self.report_gen.generate_html_report(
                            target, nuclei_results, class_counts, admin_count,
                            js_secret_count, takeover_count, leak_count, dns_issue_count
                        )
                else:
                    error_line("Target cannot be empty")
                input(f"\n  {C.CY}Press Enter to continue...{C.R}")
            else:
                error_line("Invalid option")
                time.sleep(1)

# ============================================================================
# TELEGRAM BOT CONTROLLER
# ============================================================================
class TelegramController:
    """Telegram Bot Controller for LostFuzzer"""

    def __init__(self, token: str, chat_id: str, fuzzer):
        self.bot = telebot.TeleBot(token)
        self.chat_id = chat_id
        self.fuzzer = fuzzer
        self.setup_handlers()

    def send_msg(self, text: str):
        try:
            self.bot.send_message(self.chat_id, text, parse_mode="Markdown")
        except Exception as e:
            print(f"Telegram error: {e}")

    def send_file(self, file_path: str):
        try:
            with open(file_path, 'rb') as f:
                self.bot.send_document(self.chat_id, f)
        except Exception as e:
            self.send_msg(f"❌ *Failed to send file:* {str(e)}")

    def setup_handlers(self):
        @self.bot.message_handler(commands=['start'])
        def start(message):
            self.send_msg("🤖 *LostFuzzer Bot Ready*\n\nAvailable commands:\n/scan <domain> - Start full scan\n/help - Show help\n/results <domain> - Download scan report")

        @self.bot.message_handler(commands=['scan'])
        def scan(message):
            parts = message.text.split()
            if len(parts) < 2:
                self.send_msg("Usage: /scan <domain>")
                return
            target = parts[1]
            self.send_msg(f"🚀 *Starting scan for {target}...*")
            try:
                # Redirect output via internal hook if needed
                self.fuzzer.run_full_scan(target)
                self.send_msg(f"✅ *Scan complete for {target}*")
            except Exception as e:
                self.send_msg(f"❌ *Scan failed:* {str(e)}")

        @self.bot.message_handler(commands=['results'])
        def get_results(message):
            parts = message.text.split()
            if len(parts) < 2:
                self.send_msg("Usage: /results <domain>")
                return
            domain = parts[1]
            report_path = Path("recon") / domain / "reports" / f"report_{domain}.html"
            if report_path.exists():
                self.send_msg(f"📄 *Sending report for {domain}...*")
                self.send_file(str(report_path))
            else:
                self.send_msg(f"❌ *Report for {domain} not found.*")

    def start_polling(self):
        print(f"[*] Starting Telegram Bot...")
        self.bot.infinity_polling()


    def interactive_menu(self):
        """Interactive menu - matches /recon pipeline steps"""
        while True:
            clear_screen()
            show_banner()
            show_profile()

            print()
            print(center_text(f"{C.CM}{C.B}✦ MAIN MENU ✦{C.R}"))
            print()

            menu = [
                (1, "Full Auto Scan (11 steps)", "Complete recon pipeline"),
                (2, "Subdomain Enum", "Chaos + subfinder + assetfinder"),
                (3, "Live Host Detection", "dnsx → httpx (status/title/tech)"),
                (4, "URL Crawl", "katana + waybackurls + gau"),
                (5, "URL Classification", "gf patterns + regex + admin panels"),
                (6, "JS File Discovery", "Extract .js files from URLs"),
                (7, "JS Secret Scan", "regex + trufflehog + secretfinder"),
                (8, "Nuclei Scans (4 types)", "Full + CVE + Misconfig + Exposed"),
                (9, "Subdomain Takeover", "subzy check"),
                (10, "Source Leak Checks", "30-sec Critical wins"),
                (11, "DNS/TLS Checks", "SPF/DMARC/AXFR/HSTS"),
                (12, "Generate Report", "HTML report"),
                (13, "Telegram Bot", "Start Bot mode"),
                (14, "Update Tools", "Update ProjectDiscovery tools + templates"),
                (15, "Exit", "Exit Lost"),
            ]

            for num, name, desc in menu:
                print(f"  [{num:2d}] {name:<25} {desc}")

            print()
            choice = input("  > Select option: ").strip()

            if choice == "15":
                print()
                success_line("Goodbye! Stay secure.")
                break
            elif choice == "14":
                update_projectdiscovery_tools()
                input(f"\n  {C.CY}Press Enter to continue...{C.R}")
            elif choice == "13":
                token = input("Enter Telegram Token: ").strip()
                chat_id = input("Enter Chat ID: ").strip()
                bot = TelegramController(token, chat_id, self)
                global_bot = bot
                bot.start_polling()
                break
            elif choice == "1":
                target = input(f"  {C.CB}{C.B}❯{C.R} {C.CW}Enter target domain: {C.R}").strip()
                if target:
                    self.run_full_scan(target)
                else:
                    error_line("Target cannot be empty")
                input(f"\n  {C.CY}Press Enter to continue...{C.R}")
            elif choice in [str(i) for i in range(2, 13)]:
                target = input(f"  {C.CB}{C.B}❯{C.R} {C.CW}Enter target domain: {C.R}").strip()
                if target:
                    self.setup_target(target)

                    if choice == "2":
                        self.recon.subdomain_enumeration(target)
                    elif choice == "3":
                        subdomains = self.output.get_file("subdomains")
                        if subdomains.exists():
                            self.recon.live_host_detection(subdomains)
                        else:
                            error_line("Run subdomain enumeration first")
                    elif choice == "4":
                        live_hosts = self.output.get_file("live_hosts")
                        self.url_discovery.harvest_urls(target, live_hosts if live_hosts.exists() else None)
                    elif choice == "5":
                        urls = self.output.get_file("urls")
                        live_hosts = self.output.get_file("live_hosts")
                        if urls.exists():
                            self.url_discovery.classify_urls(urls)
                            self.url_discovery.discover_admin_panels(live_hosts)
                        else:
                            error_line("Run URL crawl first")
                    elif choice == "6":
                        urls = self.output.get_file("urls")
                        if urls.exists():
                            self.url_discovery.js_discovery(urls)
                        else:
                            error_line("Run URL crawl first")
                    elif choice == "7":
                        js = self.output.get_file("js_files")
                        urls = self.output.get_file("urls")
                        self.secret_hunt.hunt_secrets(js if js.exists() else None,
                                                       urls if urls.exists() else None)
                    elif choice == "8":
                        live_hosts = self.output.get_file("live_hosts")
                        if live_hosts.exists():
                            self.nuclei_scanner.run_scans(live_hosts)
                        else:
                            error_line("Run live host detection first")
                    elif choice == "9":
                        subdomains = self.output.get_file("subdomains")
                        if subdomains.exists():
                            self.takeover_checker.check_takeover(subdomains)
                        else:
                            error_line("Run subdomain enumeration first")
                    elif choice == "10":
                        self.source_leak_checker.check_leaks(target)
                    elif choice == "11":
                        self.dns_tls_checker.run_checks(target)
                    elif choice == "12":
                        # Need all data for report
                        nuclei_results = {"full": 0, "cves": 0, "misconfig": 0, "exposed": 0}
                        class_counts = {}
                        for key in ["xss","ssrf","idor","sqli","redirect","lfi","rce","ssti","interesting",
                                   "cors_jsonp","host_header","upload","api_endpoints","auth_endpoints"]:
                            f = self.output.get_file(key)
                            class_counts[key] = count_lines_file(f) if f.exists() else 0
                        admin_count = count_lines_file(self.output.get_file("admin_panels"))
                        js_secret_count = count_lines_file(self.output.get_file("js_secrets"))
                        takeover_count = 0
                        leak_count = count_lines_file(self.output.get_file("source_leaks"))
                        dns_issue_count = count_lines_file(self.output.get_file("dns_issues"))
                        self.report_gen.generate_html_report(
                            target, nuclei_results, class_counts, admin_count,
                            js_secret_count, takeover_count, leak_count, dns_issue_count
                        )
                else:
                    error_line("Target cannot be empty")
                input(f"\n  {C.CY}Press Enter to continue...{C.R}")
            else:
                error_line("Invalid option")
                time.sleep(1)

# ============================================================================
# TOOL UPDATER - ProjectDiscovery tools
# ============================================================================
def update_projectdiscovery_tools():
    """Update all ProjectDiscovery tools to latest versions"""
    pd_tools = [
        ("subfinder", "github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest"),
        ("dnsx", "github.com/projectdiscovery/dnsx/cmd/dnsx@latest"),
        ("httpx", "github.com/projectdiscovery/httpx/cmd/httpx@latest"),
        ("katana", "github.com/projectdiscovery/katana/cmd/katana@latest"),
        ("nuclei", "github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest"),
        ("naabu", "github.com/projectdiscovery/naabu/v2/cmd/naabu@latest"),
        ("gowitness", "github.com/sensepost/gowitness@latest"),
    ]

    print(f"\n{C.CM}{C.B}✦  UPDATING PROJECTDISCOVERY TOOLS  ✦{C.R}\n")

    for name, pkg in pd_tools:
        info_line(f"Updating {name}...")
        cmd = f"go install -v {pkg}"
        stdout, stderr, rc = run_command(cmd, timeout=300)
        if rc == 0:
            success_line(f"{name} updated successfully")
        else:
            error_line(f"{name} update failed: {stderr[:100] if stderr else 'unknown error'}")

    # Also update nuclei templates
    info_line("Updating nuclei templates...")
    stdout, stderr, rc = run_command("nuclei -update-templates", timeout=120)
    if rc == 0:
        success_line("Nuclei templates updated")
    else:
        warn_line(f"Nuclei templates update skipped: {stderr[:100] if stderr else 'nuclei not available'}")

    print(f"\n{C.CG}{C.B}✔ All ProjectDiscovery tools updated{C.R}\n")


# ============================================================================
# MAIN ENTRY POINT
# ============================================================================
def main():
    """Main entry point - matches /recon pipeline"""
    import argparse

    parser = argparse.ArgumentParser(description="LostFuzzer - recon Pipeline (11 steps)")
    parser.add_argument("-d", "--domain", help="Target domain")
    parser.add_argument("-f", "--file", help="File with targets (one per line)")
    parser.add_argument("-o", "--output", default="recon", help="Output directory (default: recon)")
    parser.add_argument("-t", "--threads", type=int, default=50, help="Thread count")
    parser.add_argument("--fast", action="store_true", help="Fast mode: skip gau historical URLs")
    parser.add_argument("--no-banner", action="store_true", help="Skip banner")
    parser.add_argument("--interactive", action="store_true", help="Interactive mode")
    parser.add_argument("--bot", action="store_true", help="Run in Telegram Bot mode")
    parser.add_argument("--telegram-token", help="Telegram Bot Token")
    parser.add_argument("--telegram-chat-id", help="Telegram Chat ID")
    parser.add_argument("--update-tools", action="store_true", help="Update all ProjectDiscovery tools to latest")

    args = parser.parse_args()

    # Handle --update-tools first (before fuzzer init)
    if args.update_tools:
        update_projectdiscovery_tools()
        return

    fuzzer = LostFuzzer()

    if not fuzzer.initialize():
        print(f"\n{C.C1}Fatal initialization error{C.R}")
        return

    # Handle Bot mode
    if args.bot:
        if not args.telegram_token or not args.telegram_chat_id:
            print(f"{C.C1}Error: --telegram-token and --telegram-chat-id are required for bot mode{C.R}")
            return
        bot = TelegramController(args.telegram_token, args.telegram_chat_id, fuzzer)
        global_bot = bot
        bot.start_polling()
        return

    fuzzer.config.output_dir = args.output
    fuzzer.config.threads = args.threads
    fuzzer.config.save_to_file(fuzzer.config.config_file)

    if not args.no_banner:
        blinking_banner(2)

    if args.domain:
        fuzzer.run_full_scan(args.domain)
    elif args.file:
        with open(args.file, 'r') as f:
            targets = [line.strip() for line in f if line.strip()]

        for i, target in enumerate(targets, 1):
            print(f"\n{C.CY}{'='*60}{C.R}")
            print(f"{C.CY}Target {i}/{len(targets)}: {target}{C.R}")
            print(f"{C.CY}{'='*60}{C.R}\n")
            fuzzer.run_full_scan(target)
            if i < len(targets):
                time.sleep(2)
    else:
        fuzzer.interactive_menu()

if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        print(f"\n\n{C.CO}Scan interrupted. Exiting...{C.R}")
        sys.exit(0)
    except Exception as e:
        print(f"\n{C.C1}Fatal error: {e}{C.R}")
        import traceback
        traceback.print_exc()
        sys.exit(1)