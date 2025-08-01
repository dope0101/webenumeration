# webenumeration
import tkinter as tk
from tkinter import scrolledtext
import threading
import requests

class WebEnumeratorGUI:
    def __init__(self, master):
        self.master = master
        self.master.title("Web Enumeration Tool")

        # URL Entry
        tk.Label(master, text="Enter Target URL:").pack(pady=5)
        self.url_entry = tk.Entry(master, width=50)
        self.url_entry.pack(pady=5)

        # Buttons
        self.button_frame = tk.Frame(master)
        self.button_frame.pack(pady=5)

        self.scan_button = tk.Button(self.button_frame, text="Scan", command=self.start_scan)
        self.scan_button.grid(row=0, column=0, padx=5)

        self.stop_button = tk.Button(self.button_frame, text="Stop", command=self.stop_scan, state=tk.DISABLED)
        self.stop_button.grid(row=0, column=1, padx=5)

        self.quit_button = tk.Button(self.button_frame, text="Quit", command=master.quit)
        self.quit_button.grid(row=0, column=2, padx=5)

        # Output Area
        self.output = scrolledtext.ScrolledText(master, width=80, height=20)
        self.output.pack(pady=10)

        self.stop_flag = False
        self.scan_thread = None

    def start_scan(self):
        url = self.url_entry.get().strip()
        if not url.startswith("http"):
            self.output.insert(tk.END, "Please enter a valid URL (http or https).\n")
            return

        self.stop_flag = False
        self.scan_button.config(state=tk.DISABLED)
        self.stop_button.config(state=tk.NORMAL)
        self.output.insert(tk.END, f"Starting enumeration on: {url}\n")
        self.scan_thread = threading.Thread(target=self.web_enumeration, args=(url,))
        self.scan_thread.start()

    def stop_scan(self):
        self.stop_flag = True
        self.output.insert(tk.END, "Stopping scan...\n")
        self.scan_button.config(state=tk.NORMAL)
        self.stop_button.config(state=tk.DISABLED)

    def web_enumeration(self, url):
        common_dirs = [
            '/admin', '/login', '/uploads', '/config', '/backup',
            '/images', '/css', '/js', '/api', '/docs'
        ]

        for directory in common_dirs:
            if self.stop_flag:
                self.output.insert(tk.END, "Enumeration stopped by user.\n")
                break

            full_url = url + directory
            try:
                response = requests.get(full_url)
                if response.status_code == 200:
                    self.output.insert(tk.END, f"[+] Found: {full_url}\n")
                else:
                    self.output.insert(tk.END, f"[-] Not Found: {full_url}\n")
            except requests.exceptions.RequestException:
                self.output.insert(tk.END, f"[!] Error connecting to {full_url}\n")

        self.output.insert(tk.END, "Enumeration finished.\n")
        self.scan_button.config(state=tk.NORMAL)
        self.stop_button.config(state=tk.DISABLED)

# Run GUI
if __name__ == "__main__":
    root = tk.Tk()
    app = WebEnumeratorGUI(root)
    root.mainloop()
