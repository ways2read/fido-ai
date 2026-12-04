# Set up AI in Fido, one question at a time

Fido can use AI for image descriptions, headings, metadata, language detection and PDF conversion. There are many ways to provide that AI: a DAISY unlock code, your organisation's own service, a cloud provider's API key, an OpenRouter account, a model on your own network, or a model built into Fido. The **Set up AI** wizard helps you choose the right one without needing to know the jargon. If you have no API key at all, it can connect Fido to OpenRouter and Datalab for you.

## Which route is right for me?

- **DAISY member or project partner** choose **DAISY unlock code**. It is the simplest route, thanks for your collaboration!
- **No key and new to AI services:** choose **Connect with OpenRouter**. Fido will walk you through the process.
- **You already have a key from an AI provider:** choose **Yes, enter my key**.
- **Your organisation provides AI:** choose your organisation's service and ask your IT team for the address and key.
- **Your documents must stay on your computer:** choose **Keep documents local**, then LM Studio, Ollama or Fido's built-in AI.

## How it works

The wizard asks one question per page. Each answer is a large button with a second line explaining what it means. Many answers finish the setup early, so most people see only two to four pages. At any point you can choose **Back**, or **Set up later** to close the wizard. Nothing is committed until you have connected something successfully.

It opens automatically the first time you run Fido. You can run it again whenever you like from **Settings**, under AI services, with **Set up AI step by step**.

## The questions

1. **Do you have an AI services unlock code from DAISY?** DAISY members and project partners may qualify for a code that provides access to cloud AI services. Enter it and you're done.
2. **Does your organisation provide an AI service?** Choose Microsoft Foundry (Azure) or another service such as Vercel AI Gateway or Cloudflare AI Gateway. Your IT team can give you the address and a key if one is needed. For Foundry, Fido finds the models deployed on the resource, and you choose one.
3. **Where would you like your documents processed?** This is the privacy question.
   - *Cloud AI* gives the best quality and speed. Choose a provider that offers zero data retention and doesn't train on your files.
   - *Keep documents local* keeps files on your computer or local network. Processing is slower and slightly less advanced.
4. **Do you have an API key?** There are three answers:
   - **Yes, enter my key.** Pick a provider (Google Gemini, OpenAI, Anthropic, Mistral, Alibaba Qwen, xAI, Moonshot, or an aggregator such as OpenRouter, Requesty or Together AI) and paste your key. The wizard has a button that opens the provider's page for getting a key. Fido tests the key before saving it, and tells you plainly if it was refused, the account has no credit, or the provider couldn't be reached. Fido then picks a suitable model for you, one that gives good results at a moderate price rather than the most expensive flagship.
   - **No, connect with OpenRouter.** Sign in to OpenRouter, or create an account, in your web browser, and Fido gets a key of its own. See [Connect with OpenRouter](#connect-with-openrouter) below.
   - **No, run AI myself.** Go on to the AI you can run on your own computer or network.
5. **LM Studio or Ollama?** Fido looks for these running on your computer and offers whatever it finds. You can also enter the address of one running on another computer on your network. Fido connects, lists the models, and tests the one you choose.
6. **Built-in AI.** If none of the above applies, Fido can download and run models on your computer, so documents never leave your device. Recommended models are preselected for your hardware, and Fido shows the download size before it starts. You can pause a download and carry on later.

## Connect with OpenRouter

OpenRouter gives you AI models from Google, OpenAI, Anthropic and others with one account. You pay OpenRouter for what you use: describing an image usually costs less than one US cent.

Your OpenRouter account, and anything you pay, is an agreement between you and OpenRouter. DAISY is not part of it and receives no money from it.

1. Choose **Connect with OpenRouter**. Fido opens OpenRouter in your web browser.
2. Sign in or create an account. OpenRouter asks you to authorize Fido and shows a spending limit for Fido's key. It starts at 5 US dollars, and you can change it there or later.
3. Choose **Authorize**. Your browser shows a page from DAISY saying Fido is connected, and Fido comes back to the front. While it waits, the wizard says so, and you can choose **Stop waiting** to try again.
4. The wizard shows **Fido is connected to OpenRouter**, with the model Fido will use for image descriptions, language detection and the other AI features. A **Check usage** button shows what Fido has spent and how much of its spending limit is left. Choose **Continue** to choose how PDFs are converted.

If your web browser can't get back to Fido, for example because of a firewall, choose **Paste a code instead**. OpenRouter then shows a code that you copy into Fido. A code works once, for 10 minutes.

Fido asks OpenRouter to send your documents only to providers that keep no data (zero data retention). If a model you choose later has no such provider, Fido says so rather than sending your document somewhere else.

### If the account has no credit

A new OpenRouter account has no credit, so Fido checks before going on. If there is none, the wizard offers:

- **Add credit on OpenRouter**, which opens OpenRouter's credits page in your web browser.
- **Check again**, once you have paid. Credit can take a minute to show up.
- **Try a free model on one image**, to see what an image description looks like before you pay. Free models may keep the images you send and use them to train AI, so only use an image that is not confidential. Free models are often busy: if it fails, try again in a minute.
- **Other ways to use AI**, for example AI on your own computer.

If the account has credit but Fido's key has reached its spending limit, the wizard offers **Raise the limit on OpenRouter** instead.

## Choosing how PDFs are converted

After you connect a key, OpenRouter or a server, the wizard asks how Fido should convert PDFs, because that is chosen separately from the AI used for everything else. Depending on what you've set up, the options include:

- **Marker by Datalab (recommended)**, offered when you use cloud AI. It is a specialist PDF service with accurate headings, tables and maths, and the same Datalab key lets you analyze and tag PDFs. New Datalab accounts get credit to try it, and data retention is off by default.
- AI reading each page as an image (best for scans, complex layouts and maths; cloud providers charge per page)
- Fido's built-in PDF conversion on your computer (reads scans, sends nothing anywhere, one-off download)
- Basic conversion without AI (fast and private, but only for PDFs that already contain text)

If you choose Marker and haven't entered your own Datalab key, the wizard walks you through getting one: it opens Datalab's site, you paste the key, and Fido tests it before saving. If you cancel, you stay on the PDF page and can choose something else.

## The last page

The wizard finishes by listing what Fido will use for each kind of task, and says where your documents will go: to a named cloud provider, to your organisation's server, or nowhere because they stay on your computer. If you chose Marker, it also says that PDFs are sent to Datalab to be converted.

Everything the wizard sets is an ordinary Fido setting, so you can review or change any of it later in Settings. Other specialist PDF services, such as Mistral OCR, can be added there too.

## Your agreement is with the provider

DAISY has no legal or financial interest in the AI services you choose to use with Fido. Any agreement, account, payment or terms of use is between you and the company that provides the service, whether that is OpenRouter, Datalab, a cloud AI provider, or your own organisation. DAISY doesn't receive money from them. The wizard is there to help you get up and running quickly, so you can get on with making accessible content. Please read each provider's terms, including how it handles your data, before you rely on it.

## Keeping an eye on costs

- **OpenRouter:** in Settings, the **Check usage** button next to your OpenRouter key shows what Fido's key has spent and its remaining limit, with a link to OpenRouter's credits page.
- **Datalab:** Datalab shows usage and remaining credit only on its own website, so the **Check usage** button next to your Datalab key in Settings opens Datalab's dashboard.
- **After a Marker conversion**, the cost report shows what Datalab actually charged for that PDF, not an estimate.
- **If your Datalab credit runs out**, Fido says so plainly and offers to open Datalab's dashboard to add credit.

## Accessibility

The wizard is built for keyboard and screen reader use. Each page's title is announced when it appears, focus lands on the first control, every field has a proper label, and each answer button is read as its two lines together. It follows Fido's light and dark themes.
