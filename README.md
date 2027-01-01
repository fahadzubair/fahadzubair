# Hi, I'm Fahad Zubair

I build AI and backend software for jobs where a wrong answer is expensive: charging a patient's card, emailing a club's customers, or training a model on bad data.

I work at [Devsinc](https://www.devsinc.com). The first three projects below are working demos, based on problems I've solved in real products. All the code is new, and no client data is used.

**[Connect with me on LinkedIn](https://www.linkedin.com/in/fahad-zubair/)**

## Featured projects

### [Sketch Vision](https://github.com/fahadzubair/sketch-vision-fine-tuning): teaching a photo model to understand drawings

It finds hand drawings in videos, labels them, and fine-tunes a model on them. Trained on a well-known sketch dataset, the model got 52% of real hand drawings right. Adding the sketches this pipeline found raised that to **85%**. The whole thing installs and runs with no internet.

`Python` `PyTorch` `OWL v2` `CLIP` `ResNet-50` `Docker`

<a href="https://github.com/fahadzubair/sketch-vision-fine-tuning"><img src="https://raw.githubusercontent.com/fahadzubair/sketch-vision-fine-tuning/main/docs/sketches.png" alt="Drawings found in videos, and new drawings named by the model before and after fine-tuning" width="640"></a>

### [CliniPay](https://github.com/fahadzubair/clinipay): medical bills, paid monthly

If the connection drops while a card is being charged, did the patient pay? CliniPay holds the payment and checks, so **no card is charged twice**. Patient names and treatments are encrypted, and card numbers are never stored.

`Java 21` `Spring Boot` `Spring Security` `SQL`

<a href="https://github.com/fahadzubair/clinipay"><img src="https://raw.githubusercontent.com/fahadzubair/clinipay/main/docs/screenshot.png" alt="CliniPay holding a payment after a lost connection" width="640"></a>

### [MyTickets](https://github.com/fahadzubair/mytickets): an AI sales team for stadiums

Five AI agents find likely ticket buyers, explain each pick, and write the messages. **Nothing is sent until a person approves it**, even if a web page tries to trick the agents.

`Python` `FastAPI` `Claude` `Multi-agent`

<a href="https://github.com/fahadzubair/mytickets"><img src="https://raw.githubusercontent.com/fahadzubair/mytickets/main/docs/screenshot.png" alt="MyTickets listing likely buyers with the reasons each one was picked" width="640"></a>

### [Ecommerce ELT Pipeline](https://github.com/fahadzubair/ecommerce-elt-pipeline): from raw data to a warehouse

It moves sample store data from an API to S3 and Snowflake, then uses dbt to shape it into a star schema that's ready for analysis. You run it from a Streamlit control panel.

`Python` `AWS S3` `Snowflake` `dbt` `Streamlit`

## How I work

- **I test the tests.** In the first three projects, I broke the code on purpose to see if the tests would notice. When they missed something, I made them stronger.
- **I write down the limits.** Those projects also say what they can't do yet, or what a real launch would still need.

## Tools I use

- **AI:** PyTorch, Transformers, OpenCV, scikit-learn, Claude
- **Backend:** Python, FastAPI, Java, Spring Boot
- **Data:** SQL, Snowflake, dbt, AWS S3
- **Delivery:** Docker, GitHub Actions
