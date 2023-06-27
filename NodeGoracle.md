#  Goracle Node 
![goracle](https://img3.teletype.in/files/a1/62/a162adb0-3ca7-4155-b023-c090dbf1ae4e.png)
 ### Server Requirements (VPS)
* **Cpu: 1-2 cores**
* **Ram: 4gb**
* **Storage: 10gb SSD**
* **Fast Internet**
* **Ubuntu: 20.04+**


## Installation

### 1. Init Goracle Node
`sudo wget -qO /usr/bin/goracle https://staging.dev.goracle.io/downloads/latest-staging/goracle && sudo chmod u+x /usr/bin/goracle`

![gora](https://img2.teletype.in/files/19/c3/19c31c1b-5ccc-47b9-8916-a406002c8799.png)

`goracle init`

Cli output Example:
![cli](https://img2.teletype.in/files/d7/02/d70254b0-b417-42f5-a19c-ce1d3686185b.png)
1.1
* Continue? [y/N]?
* Use Algonode Algorand API service (recommended)? [Y/n]?
> answer Y both 1st and 2nd time

1.2 
* Enter Algonode API auth token or press enter for free-tier default:
> Press Enter
1.3
* Enter your main Algorand account address:

1. Go to https://testnet-app.goracle.io/nodes/optin, connect with your wallet and copy the address (highlighted on screenshot)

![gora](https://img2.teletype.in/files/d8/77/d8772896-e443-4c56-979a-bf6478e42bd6.png)
2. And paste it in terminal:

![term](https://img4.teletype.in/files/ba/a8/baa8b9a9-5d2f-44e6-a6f8-0c906cf8d3a7.png)
3. Then press **Enter**.

## 1.4 Register your participation address
1. Open the participation address registration link in your browser. The link is highlighted on screenshot:
![go](https://img1.teletype.in/files/00/50/00502481-5fac-4ba7-86eb-3feb511f6ddb.png)

2. The page should look like this (you may need to connect your Pera wallet again):

![gg](https://img4.teletype.in/files/f7/34/f734da10-8e2b-448a-a0db-c9b19aa2c370.png)

3. Press **Register **(green button).
4. Confirm transactions in your wallet (for Pera you should check your mobile app)
If you get the following error after you have confirmed the transactions, please check that you've enabled pop-ups and you have Algos in your wallet ([faucet](https://bank.testnet.algorand.network/)).

![faucet](https://img3.teletype.in/files/6b/f4/6bf4abb8-675a-48fa-a2c7-71454e51b017.png)


Then you will need to [top up (use the faucet)](https://bank.testnet.algorand.network/) for your participation address (highlighted on screenshot)
![ss](https://img2.teletype.in/files/1f/1c/1f1c2b93-385f-4aa8-97e2-5dbc69acb0ff.png)


The next step is only for those who have received their access codes. If you haven't, just skip it, you'll still be able to install the node and relay the feeds, but won't participate in the consensus. You will also still complete "Run A Node" task.


## 1.5 Stake tokens (requires access code)
1. Press "Get Test Gora"

![goa](https://img3.teletype.in/files/66/d5/66d5c408-3a57-48a7-9542-09d60424d19f.png)

2. Paste your code

![code](https://img1.teletype.in/files/c0/e5/c0e5629f-85e1-41a8-b2e9-a5baffff532b.png)

![code](https://img2.teletype.in/files/d5/e0/d5e03e66-a528-4caa-b19b-a5225aca044c.png)

3. Add stake

![stack](https://img2.teletype.in/files/15/b5/15b544be-30ab-43e3-b5ac-3fee4466a4a9.png)

![stack](https://img3.teletype.in/files/63/f0/63f02605-5cb5-4a32-8fbc-f93ea5142700.png)


Then confirm your actions in the wallet and you will see that your stake has increased:


![inns](https://img4.teletype.in/files/b3/b7/b3b72ede-6e69-4f5f-90f9-f000b7d361fa.png)


## 1.6 Last step! Return to the terminal and press Enter.
2. Install docker
`bash <(wget -qO- https://raw.githubusercontent.com/ttimmatti/dependencies/main/docker.sh)`

You should see similar output (there can be a lot more output lines, it's ok):


![test](https://img1.teletype.in/files/cc/41/cc415495-61ce-44eb-91ea-01538d9a767f.png)


3. Run the node

`goracle docker-start --background`

![ss](https://img2.teletype.in/files/dc/45/dc459188-ad2e-456b-8e41-a2be174ad1df.png)

4. Check the logs

`docker logs -f goracle-nr`

> Press Ctrl+c to exit logs

![log](https://img2.teletype.in/files/de/73/de7340f6-c05e-47bd-b3e2-896e61bb5954.png)
Great! You have successfully set up a Goracle Node! Hooray!!!