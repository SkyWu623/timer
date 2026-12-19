# Timer 練習紀錄

## 這是什麼
### 這是一個用 C# WinForm 寫的倒數計時器，可以輸入時、分、秒，按下開始倒數，時間到跳出提示。
### UI非常簡陋
### 但挺實用的!哈哈

### 程式碼如下:
```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Diagnostics;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Time
{
    public partial class Form1 : Form
    {
        public static bool pause = true;
        public Timer timer = new Timer();
        public DateTime Time = new DateTime();
        public Form1()
        {
            InitializeComponent();
            this.Text = "Timer";
        }

        private void button1_Click(object sender, EventArgs e)
        {
            if (pause == false)
            {
                button1.Text = "▶️";
                pause = true;
                timer1.Stop();
                MessageBox.Show("Stop");
                return;
            }

            if(int.TryParse(textBox1.Text.Trim(), out int h) && h >= 0&& int.TryParse(textBox2.Text.Trim(), out int m) && m >= 0&& int.TryParse(textBox3.Text.Trim(), out int s) &&s >= 0)
            {
                button1.Text = "⏸️";
                pause = false;
                timer1.Start();
            }
            else
            {
                MessageBox.Show("Please input the time.");
                return;
            }

        }

        private void timer1_Tick(object sender, EventArgs e)
        {
            int s = int.Parse(textBox3.Text.Trim());
                int m = int.Parse(textBox2.Text.Trim());
                    int h = int.Parse(textBox1.Text.Trim());
            if(h == 0 && m == 0 && s == 0)
            {
                timer1.Stop();
                pause = true;
                button1.Text = "▶️";
                MessageBox.Show("Time's up!");
                return;
            }
            if (s ==0)
            {
                textBox2.Text = (m - 1).ToString();
                textBox3.Text = 59.ToString();
                if (m == 0)
                {
                    textBox1.Text = (h - 1).ToString();
                    textBox2.Text =59.ToString();
                }
                else
                {
                    textBox2.Text = (m - 1).ToString();
                    textBox3.Text = "59";
                }
            }
            else
                textBox3.Text = (s - 1).ToString();
        }
    }
}
```
