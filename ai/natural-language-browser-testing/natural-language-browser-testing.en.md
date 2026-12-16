![Dark abstract digital glitch art with sharp red and blue geometric fragments symbolizing hidden software bugs caught during AI-assisted development.](https://cdn.thenewstack.io/media/2026/12/cdb321ba-aakash-dhage-5q0qow4l3le-unsplash-1024x576.jpg)

I’ve found a faster way to test my code: describe what I want to test in plain English, run it from my terminal, and let a tool do the clicking.

I needed this because I’ve been [using AI coding agents](https://thenewstack.io/ai-agents-outpacing-testing/), especially Claude Code and Codex, to build fast. But speed doesn’t help if I still have to open the browser manually, click through the app, and confirm everything works. I was doing that every time, for every change.

> “Speed doesn’t help if I still have to open the browser manually, click through the app, and confirm everything works.”

The tool I used to solve this problem is [Kane CLI](https://www.testmuai.com/kane-cli/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=browser-tests-from-my-terminal), built by TestMu AI (formerly LambdaTest). You give it a plain-English description of what you want it to test, and it opens a real Chrome browser, performs the task you asked for, and tells you whether it worked.

Let me walk you through how I used it to test an application I built, including a bug it caught that I wasn’t expecting.

## Getting Kane CLI set up

Before I could use Kane CLI, I had to install it on my local machine. I wasn’t sure what to expect, but it turned out to be one of the easier parts of the whole process.

I ran this command in my terminal, and within a few seconds, it was ready to go:

```

npm install -g @testmuai/kane-cli

```

One thing to know: if you’re installing with npm, you’ll need Node.js 18 or higher and Chrome installed separately, since npm doesn’t bundle it. If you’re on macOS or Linux, you can also use Homebrew, which installs Chrome for you automatically and skips the Node.js requirement entirely.

```

brew install LambdaTest/kane/kane-cli

```

The [installation docs](https://www.testmuai.com/docs/kane-cli-installation) cover platform-specific details if you run into anything unexpected.

After installing Kane CLI, I needed to log in before I could use it. I ran:

That command opened my browser and showed me an authorization screen, asking me to confirm that I wanted Kane CLI to access my [**TestMu AI**](https://www.testmuai.com/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=browser-tests-from-my-terminal) account.

![Screenshot of Kane CLI requesting access of TestMu AI account.](https://cdn.thenewstack.io/media/2026/12/caa1a17e-image1-1024x582.png)

After approval, the browser displayed a quick confirmation. I was signed in, and I could head back to my terminal.

![Screenshot of login confirmation.](https://cdn.thenewstack.io/media/2026/12/6e976ee5-image3-1024x575.png)

And that was it. Kane CLI was installed, authenticated, and ready to start testing.

## Running browser tests from the terminal

The app I tested is a Next.js project I was already working on. It has a checkout page where you pick a product, choose a quantity, and optionally enter a coupon code before completing a purchase. Nothing too complicated, but enough going on to give Kane CLI something real to test.

That checkout page is what I pointed Kane CLI at for every test in this guide.

### Coupon verification

The first thing I wanted to check was whether applying a coupon code actually changed the total the way it was supposed to. My checkout page has a coupon field, and entering SAVE20 should cut 20% off the price.

So I described that in plain English and ran it as a command in my terminal. The command has three parts:

* **`kane-cli run`**, which tells Kane CLI to start a new test
* A sentence in quotes, written in plain English, that describes exactly what I want it to check
* **`--url`**, followed by the page I want Kane CLI to open and test against

Here’s what I ran:

```

kane-cli run 'Enter the coupon code SAVE20 and verify the final total shows $80.00' --url http://localhost:3000/checkout

```

Kane CLI opened Chrome, navigated to the checkout page, entered SAVE20 in the coupon field, and read the final total from the order summary to verify it against my expectations.

![Screenshot of Kane CLI carrying out the task and passing it in 4 steps.](https://cdn.thenewstack.io/media/2026/12/ead3995d-image2-1024x581.png)

It passed in 4 steps. Kane confirmed the coupon was applied, and the final total came to exactly $80.00, as expected.

### Quantity verification

Next, I wanted to verify that changing the quantity correctly updated the total. If I change the quantity from 1 to 2, the total should double.

I described that and ran it the same way:

```

kane-cli run 'Change the quantity from 1 to 2 and verify the final total shows $200.00' --url http://localhost:3000/checkout

```

Kane CLI opened the checkout page, updated the quantity field from 1 to 2, and verified the final total against my expectations.

![Kane CLI passing the next test in 4 steps.](https://cdn.thenewstack.io/media/2026/12/8210c94c-image5-1024x528.png)

It passed in 4 steps too. The total updated to $200.00, confirming the quantity change was reflected correctly in the order summary.

### A bug Kane CLI caught

Before I got the discount logic right, Kane CLI [caught a bug](https://thenewstack.io/ai-generated-tests-false-passes/) in my code.

I ran the same coupon test you saw earlier, expecting the same pass:

```

kane-cli run 'Enter the coupon code SAVE20 and verify the final total shows $80.00' --url http://localhost:3000/checkout

```

Instead, it failed. Kane entered SAVE20, read the final total, and got $90.00 instead of $80.00.

![Screenshot of Kane CLI applying the 20% coupon, yet only getting a 10% discount.](https://cdn.thenewstack.io/media/2026/12/ead060a8-image4-1024x629.png)

What made this useful wasn’t just that it failed; it was what Kane CLI told me. It noted that the coupon was accepted and applied, but checkout applied only a 10% discount to the $100 item, not the 20% the coupon was supposed to provide. So instead of a $20 discount, it only cut off $10, landing on $90.00 instead of $80.00.

> “The discount logic was applying the wrong percentage, even though the page copy still said ‘SAVE20 applied, 20% discount added.'”

That’s when I realized the bug wasn’t in my test. It was in my code. The discount logic was applying the wrong percentage, even though the page copy still said “SAVE20 applied, 20% discount added.”

Once I fixed the calculation, I reran the same test, and it passed with the total landing on $80.00, which is the result you saw in the coupon verification section above.

## What I learned from the experiment

Plain English objectives worked exactly as expected for both the coupon and quantity checks. I described what I wanted to verify, and Kane CLI did it without me [writing a single line](https://thenewstack.io/automate-ai-agent-verification/) of test code.

What stood out more was how Kane CLI explained itself when something failed. It didn’t just say “failed”; it told me exactly why, which made the failure useful instead of just a red X to ignore.

A few things didn’t go smoothly on the first try, and they’re worth calling out:

* **Stale browser state**: One of my early runs failed because text from a previous run was still in the coupon field. Refreshing the page before each run fixed it.
* **Shell quoting**: This one had nothing to do with Kane CLI. I originally put “**$80.00″** in double quotes. The shell interpreted **$8** as a positional parameter and expanded it before Kane CLI ever received the command, turning **$80.00** into **0.00**. Switching to single quotes stopped the shell from expanding the **$**. It’s an easy trap if your objective contains a dollar sign, especially since Kane CLI never sees the mistake; it just runs whatever the shell hands it. It’s worth noting that Kane CLI’s own documentation examples use double quotes, so anyone copying that pattern with a price in their objective could run into the same thing.

> “It didn’t just say ‘failed’; it told me exactly why, which made the failure useful instead of just a red X to ignore.”

As for the limitations, Kane CLI only tests what you point it at. It needs a URL it can reach, whether that’s local, staging, or production, and it checks the specific outcome you describe. It doesn’t explore your app on its own or look for unrelated issues elsewhere on the page.

## Where this workflow fits

This solved the problem I was facing at the moment. It lets me verify that the code my AI coding agent generates actually works, without having to click through the app myself every time.

It’s also useful for quick smoke tests. Sometimes I just want to know if something still works after a change. Writing one plain English sentence for that is faster than writing and maintaining a test script.

There are probably other places Kane CLI could fit in, such as CI pipelines and regression checks, though I haven’t tested that myself. For now, this is the problem I needed it to solve, and it’s not meant to replace a full test suite. It’s a faster way to confirm that one specific thing works, right when I need to know.

## Conclusion

I didn’t expect a plain English sentence in my terminal to catch a real bug in my own code. But that’s exactly what happened. Kane CLI didn’t just confirm my checkout page worked; it caught something I would’ve missed if I’d only glanced at the page myself.

Testing from the terminal, in plain English, turned out to be more than just a faster way to click through a flow. It showed me something a quick manual check probably wouldn’t have caught.

The post [I’m running browser tests from my terminal in natural language](https://thenewstack.io/natural-language-browser-testing/) appeared first on [The New Stack](https://thenewstack.io).