from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.gridlayout import GridLayout
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput
from kivy.uix.spinner import Spinner
from kivy.uix.button import Button
from kivy.clock import Clock
from kivy_garden.matplotlib import FigureCanvasKivyAgg
import matplotlib.pyplot as plt

# colors
COLOR = {
    "white": (1, 1, 1, 1),
    "ink": (0, 0, 0, 1),
    "gold": (1.0, 0.84, 0.0, 1),
}

class Encoder:
    """Build waveform and bit indexes"""
    def __init__(self, main, sub):
        self.main, self.sub = main, sub

    def build(self, bits):
        t, v, bit_end, cur_t = [], [], [], 0.0
        if self.main == "Bipolar":
            levels = self._bipolar_levels(bits, self.sub)
            for lvl in levels:
                t += [cur_t, cur_t+1]; v += [lvl, lvl]; cur_t += 1
                bit_end.append(len(t))
            return t, v, bit_end

        last, dm = 1, 1
        for b in bits:
            b = int(b)
            if self.main == "Unipolar":
                lvl = 1 if b else 0
                t += [cur_t, cur_t+1]; v += [lvl, lvl]; cur_t += 1
            elif self.main == "Polar":
                if self.sub == "NRZ-L":
                    lvl = 1 if b else -1
                    t += [cur_t, cur_t+1]; v += [lvl, lvl]; cur_t += 1
                elif self.sub == "NRZ-I":
                    if b: last *= -1
                    t += [cur_t, cur_t+1]; v += [last, last]; cur_t += 1
                elif self.sub == "RZ":
                    lvl = 1 if b else -1
                    t += [cur_t, cur_t+.5, cur_t+.5, cur_t+1]
                    v += [lvl, lvl, 0, 0]; cur_t += 1
                elif self.sub == "Manchester":
                    f, s = (1,-1) if b else (-1,1)
                    t += [cur_t, cur_t+.5, cur_t+.5, cur_t+1]
                    v += [f,f,s,s]; cur_t += 1
                elif self.sub == "Differential Manchester":
                    if b == 0: dm *= -1
                    f, s = dm, -dm
                    t += [cur_t, cur_t+.5, cur_t+.5, cur_t+1]
                    v += [f,f,s,s]; cur_t += 1; dm = s
            bit_end.append(len(t))
        return t, v, bit_end

    def _bipolar_levels(self, bits, sub):
        lv, i, last, ones_since_last_sub = [], 0, -1, 0
        while i < len(bits):
            b = bits[i]

            # AMI
            if sub == "AMI":
                if b=='1': last *= -1; lv.append(last); ones_since_last_sub += 1
                else: lv.append(0)
                i += 1; continue

            # B8ZS
            if sub == "B8ZS" and i+8 <= len(bits) and all(ch=='0' for ch in bits[i:i+8]):
                V = last
                B = -last
                lv += [0,0,0,V,B,0,V,B]
                last = B
                i += 8
                continue

            # HDB3
            if sub == "HDB3" and i+4 <= len(bits) and all(ch=='0' for ch in bits[i:i+4]):
                V = last
                B = -last
                if ones_since_last_sub % 2 == 0:
                    lv += [B,0,0,V]  # even ones
                else:
                    lv += [0,0,0,V]  # odd ones
                ones_since_last_sub = 0
                last = V
                i += 4
                continue

            # Regular 1 or 0
            if b=='1': last *= -1; lv.append(last); ones_since_last_sub += 1
            else: lv.append(0)
            i += 1

        return lv

class SignalEncodingApp(App):
    def build(self):
        self.title = "Digital Line Coding — Animated"
        root = BoxLayout(orientation='vertical', padding=12, spacing=12)

        # form
        form = GridLayout(cols=2, spacing=10, size_hint=(1,None))
        form.bind(minimum_height=form.setter('height'))
        form.add_widget(Label(text="Binary Input:", font_size=20, height=60, size_hint_y=None))
        self.txt = TextInput(hint_text="e.g. 10111000", multiline=False,
                             font_size=22, height=60, size_hint_y=None,
                             background_color=COLOR["white"], foreground_color=COLOR["ink"],
                             cursor_color=COLOR["ink"])
        form.add_widget(self.txt)
        form.add_widget(Label(text="Encoding Type:", font_size=20, height=60, size_hint_y=None))
        self.type_spin = Spinner(text="Unipolar", values=["Unipolar","Polar","Bipolar"],
                                 height=60, size_hint_y=None,
                                 background_normal='', background_color=COLOR["white"],
                                 color=COLOR["ink"])
        self.type_spin.bind(text=self._on_type_change)
        form.add_widget(self.type_spin)
        form.add_widget(Label(text="Subtype:", font_size=20, height=60, size_hint_y=None))
        self.sub_spin = Spinner(text="—", values=["—"], height=60, size_hint_y=None,
                                background_normal='', background_color=COLOR["white"],
                                color=COLOR["ink"], disabled=True)
        form.add_widget(self.sub_spin)
        root.add_widget(form)

        # controls
        controls = BoxLayout(size_hint=(1,None), height=64, spacing=10)
        self.btn_start = Button(text="Start Animation", size_hint=(.5,1), font_size=18,
                                background_normal='', background_color=COLOR["gold"], color=COLOR["ink"])
        self.btn_start.bind(on_press=self.start_animation)
        self.btn_pause = Button(text="Pause", size_hint=(.25,1), font_size=18,
                                background_normal='', background_color=COLOR["ink"], color=COLOR["white"])
        self.btn_pause.bind(on_press=self.toggle_pause)
        self.btn_reset = Button(text="Reset", size_hint=(.25,1), font_size=18,
                                background_normal='', background_color=COLOR["white"], color=COLOR["ink"])
        self.btn_reset.bind(on_press=self.reset_all)
        for b in (self.btn_start, self.btn_pause, self.btn_reset): controls.add_widget(b)
        root.add_widget(controls)

        # figure
        self.fig, self.ax = plt.subplots(figsize=(8,3))
        self.ax.set_facecolor('white')
        self.canvas = FigureCanvasKivyAgg(self.fig)
        root.add_widget(self.canvas)

        # state
        self.time_full=[]; self.volt_full=[]; self.bit_end_idx=[]
        self.frame=0; self.ev=None; self.paused=False
        return root

    def _on_type_change(self, sp, text):
        if text=="Unipolar": self.sub_spin.values=["—"]; self.sub_spin.text="—"; self.sub_spin.disabled=True
        elif text=="Polar": self.sub_spin.values=["NRZ-L","NRZ-I","RZ","Manchester","Differential Manchester"]; self.sub_spin.text="NRZ-L"; self.sub_spin.disabled=False
        elif text=="Bipolar": self.sub_spin.values=["AMI","B8ZS","HDB3"]; self.sub_spin.text="AMI"; self.sub_spin.disabled=False

    def start_animation(self, *_):
        s=self.txt.text.strip().replace(" ","")
        if not s or any(ch not in "01" for ch in s): return self._error("Enter valid binary 0/1")
        main, sub = self.type_spin.text, None if self.sub_spin.disabled else self.sub_spin.text
        enc=Encoder(main, sub if sub!="—" else None)
        self.time_full, self.volt_full, self.bit_end_idx=enc.build(s)
        self.frame=0; self.paused=False; self.btn_pause.text="Pause"
        self._draw_until(0)
        if self.ev: self.ev.cancel()
        self.ev=Clock.schedule_interval(self._tick, .4)

    def toggle_pause(self,*_):
        if not self.ev: return
        self.paused=not self.paused
        self.btn_pause.text="Resume" if self.paused else "Pause"

    def reset_all(self,*_):
        if self.ev: self.ev.cancel(); self.ev=None
        self.paused=False; self.btn_pause.text="Pause"; self.frame=0
        self.time_full=[]; self.volt_full=[]; self.bit_end_idx=[]
        self.ax.clear(); self.ax.set_facecolor('white'); self.ax.grid(True, color="#CCC")
        self.canvas.draw()

    def _tick(self,dt):
        if self.paused: return
        if self.frame>=len(self.bit_end_idx): 
            if self.ev: self.ev.cancel(); return
        self.frame+=1; self._draw_until(self.frame)

    def _draw_until(self,n):
        self.ax.clear(); self.ax.set_facecolor('white'); self.ax.grid(True,color="#DDD")
        if n==0: 
            self.ax.set_ylim(-2,2); self.ax.set_xlim(0,1)
        else:
            end = self.bit_end_idx[n-1]
            t = self.time_full[:end]; v = self.volt_full[:end]
            xmax = self.time_full[self.bit_end_idx[-1]-1] if self.bit_end_idx else 1
            self.ax.set_ylim(-2,2); self.ax.set_xlim(0,max(1.0,xmax))
            self.ax.step(t,v,where='post',color='black',linewidth=2)

            # Draw red dots at each bit
            for idx in self.bit_end_idx[:n]:
                self.ax.plot(self.time_full[idx-1], self.volt_full[idx-1], 'ro', markersize=5)

            # Draw binary string on top
            bit_text_y = 1.7
            bit_str = self.txt.text.strip().replace(" ","")
            for i, bit in enumerate(bit_str[:n]):
                self.ax.text(i+0.5, bit_text_y, bit, ha='center', va='bottom', color='blue', fontsize=12)

            title = self.type_spin.text + ("" if self.sub_spin.disabled else f" — {self.sub_spin.text}")
            self.ax.set_title(title)

        self.ax.set_xlabel("Time"); self.ax.set_ylabel("Voltage"); self.canvas.draw()

    def _error(self,msg):
        from kivy.uix.popup import Popup
        Popup(title="Error", content=Label(text=msg), size_hint=(.7,.3)).open()

if __name__=="__main__": SignalEncodingApp().run()# signal-mobile-app
app for representing signals
