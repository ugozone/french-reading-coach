# French Reading Coach

French Reading Coach is an open-source web application that helps learners of French practise reading aloud and improve their pronunciation. A student reads a French text, records it, and gets immediate feedback on what they said.

It was created by Jamike Ugochukwu Okoroji, Department of Modern Languages and Classics, The University of Alabama, for use in French language and phonetics classes.

## What it does

- **Pronunciation practice.** Students read their own text or a teacher text aloud. The app transcribes the recording with OpenAI Whisper, gives a similarity score, and marks each word as matched or missed.
- **IPA and phonetic feedback.** Words are shown in the International Phonetic Alphabet (phonemizer with eSpeak NG), with target IPA and explanations of French liaison.
- **Acoustic analysis.** Recordings can be measured with Praat through Parselmouth.
- **Model reading.** Students can listen to the text read aloud in French (gTTS) before they record.
- **Teacher texts.** Graded reading texts from CEFR levels A1 to C2, each with a focus, target words and a teacher tip.
- **Guided Reading** with automatic saving, feedback and retries.
- **Weekly Speaking Lab** for FRE 101, with interactive listening, pronunciation, speaking and grammar tasks.
- **Grammar Game** and a **Progress** dashboard.
- **Teacher Dashboard.** Teachers activate access by invitation, assign tasks and follow their students' progress.
- **Research Beta tab.** Research data collection is off by default (`RESEARCH_MODE = "false"`). See `PUBLIC_BETA_RELAUNCH.md` before turning it on.

Students can use Pronunciation, Grammar and Guided Reading as guests. A student profile is optional and is only needed for saved progress, assignments and teacher tracking.

## Running it locally

Requirements: Python 3.10 or later, FFmpeg and eSpeak NG.

```bash
git clone https://github.com/ugozone/french-reading-coach.git
cd french-reading-coach
python -m venv venv
source venv/bin/activate        # on Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Install the system tools (`packages.txt` lists them for Streamlit Community Cloud):

```bash
# macOS
brew install ffmpeg espeak-ng
# Ubuntu or Debian
sudo apt install ffmpeg espeak-ng
```

Accounts and progress are stored in Supabase. Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and fill in your own values. At minimum you need:

```toml
SUPABASE_URL = "https://your-project.supabase.co"
SUPABASE_ANON_KEY = "your-anon-key"
```

The example file also lists the optional email (SMTP) and research settings. Never commit `secrets.toml`, and never expose the Supabase service-role key. The file is already listed in `.gitignore`.

For teacher access and email notifications, see `TEACHER_ACCESS_PROTOCOL.md`, `TEACHER_ACCESS_SETUP.sql` and `EMAIL_NOTIFICATION_SETUP.md`.

Then start the app:

```bash
streamlit run app.py
```

## Privacy

Student results are saved to the Supabase project you configure, not to this repository. The research logger is designed not to store names, email addresses, raw audio or speech transcripts. Keep research mode off until you have the required institutional (IRB) approval, and follow your institution's rules on student data.

## How to cite

If you use French Reading Coach in teaching or research, please cite it. The citation details are in `CITATION.cff`, and GitHub shows them under "Cite this repository".

Okoroji, J. U. (2026). *French Reading Coach: A read-aloud pronunciation practice application for French learners* (Version 1.0.0) [Computer software]. https://github.com/ugozone/french-reading-coach

## License

This project is licensed under the GNU General Public License v3.0. See `LICENSE`. It uses phonemizer and eSpeak NG, which are also licensed under the GPL.

## Author

Jamike Ugochukwu Okoroji
ORCID: [0009-0006-0682-0466](https://orcid.org/0009-0006-0682-0466)
GitHub: [ugozone](https://github.com/ugozone)
