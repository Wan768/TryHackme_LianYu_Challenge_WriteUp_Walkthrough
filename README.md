Lian Yu Walkthrough

1. I start by scanning the targeted ip using nmap -sC -sV to detect any open ports. the open ports are ftp, ssh, http and rcpbind
<img width="1109" height="671" alt="image" src="https://github.com/user-attachments/assets/c7bdd4cd-cb43-4e91-aae7-f0b3e0bedaef" />

2. Since the http port is open, i decided to check the web address out. It shows a lore based on the tv series "Arrow". I also inspect the source code and found nothing helpful
<img width="1331" height="741" alt="image" src="https://github.com/user-attachments/assets/4b0e88fa-6135-41c7-b369-e612e31d153a" />

3. Since the web page is available, i use the gobuster command with medium text to see any directories available connected to the ip
<img width="1144" height="378" alt="image" src="https://github.com/user-attachments/assets/4f7219b1-59f2-43bd-a700-777f46c43f8f" />

4. I inspect the source code of ip/island/ and found a code word called vigilante. I tried to enter ip/island/vigilante to see if there is an extra DR but nothing appears
<img width="990" height="436" alt="image" src="https://github.com/user-attachments/assets/bae2b1f5-0491-4bb8-8da7-5bdee4cf5319" />

5. I tried gobuster again with the /island at the address
<img width="1027" height="407" alt="image" src="https://github.com/user-attachments/assets/5fa48138-5858-4424-924f-813d868e1264" />

6. I entered the web addresss with  /island/2100, it shows what supposed to be a youtube video but it doesn't show anything
<img width="1128" height="687" alt="image" src="https://github.com/user-attachments/assets/6a22ebd5-fb92-4656-bd13-902a770b314e" />

7. Inspecting the source code, I found the next clue which is .ticket
<img width="622" height="271" alt="image" src="https://github.com/user-attachments/assets/e3bef971-8d0f-4087-9c0c-b497e142d20b" />

8. I run gobuster again and instead of searching for directories, I search for a file with .ticket at the end
<img width="1116" height="405" alt="image" src="https://github.com/user-attachments/assets/a2f6a429-3111-4697-9062-c54a60af7410" />

9. I enter the ip/islan/2100/.ticket and this coded key appeared
<img width="841" height="180" alt="image" src="https://github.com/user-attachments/assets/58cbf317-e19e-49ac-9264-92bf471f23a1" />

10. I tried to decode the message from base32 and based 58. using base58, the message appeared seems to be a password
<img width="601" height="244" alt="image" src="https://github.com/user-attachments/assets/9390d549-a83a-4f90-afa1-8579c6cb6fd2" />
<img width="576" height="238" alt="image" src="https://github.com/user-attachments/assets/024d2bf5-b1e2-4df2-8b3b-cb920826d1b7" />

11. I logged in using ftp  and enter vigilante for the username and the password from decoding. I typed ls -al to see what appeared.
<img width="693" height="435" alt="image" src="https://github.com/user-attachments/assets/18e04d0d-b1d8-4766-bda8-8326ce273926" />

12. From the directories, i downloaded the three images in the dr. The Leave_me_alone.png is corrupted
<img width="720" height="366" alt="image" src="https://github.com/user-attachments/assets/d4b06439-c39e-489d-ac2f-1fda9c38b2a2" />
<img width="984" height="678" alt="image" src="https://github.com/user-attachments/assets/a4c92b59-beee-42e5-96f9-1b9540378bd5" />
<img width="445" height="704" alt="image" src="https://github.com/user-attachments/assets/c060ea41-f7d9-40e1-a619-fc9d63e0e14e" />
<img width="541" height="480" alt="image" src="https://github.com/user-attachments/assets/adce5bcf-0d47-487d-baf5-215627459b52" />

13. I lookup how to uncorrupt a corrupt image use hex editor. the first 8 bit of the Leave_me_alone.png is not correct according to png format  
<img width="958" height="703" alt="image" src="https://github.com/user-attachments/assets/3a485d52-ad48-4dc4-8d10-77488839c431" />

14. After Uncorrupting the image, the password appears on the photo
<img width="846" height="597" alt="image" src="https://github.com/user-attachments/assets/12dbcfd0-a6c1-40d2-a8a6-24a3e962c647" />

15. I used steghide command on aa.jpg and Queen's_Gambit.png. there is a password input on the aa.jpg. I entered the password and then ss.zip file has been extracted
<img width="550" height="174" alt="image" src="https://github.com/user-attachments/assets/c05db24a-3b08-456b-8fed-5964e3baf043" />

16. After unzipping the file, 2 files appeared on my folder. after running cat command on both, a term metahuman appeared on shado, 
<img width="473" height="120" alt="image" src="https://github.com/user-attachments/assets/40e521a6-f12e-48fd-920f-960ceda8bf5c" />
<img width="749" height="232" alt="image" src="https://github.com/user-attachments/assets/d0d10ffc-0bde-4712-afb8-73372dfeb985" />

17. going back to the ftp account, there is a file call .other_user
<img width="693" height="435" alt="image" src="https://github.com/user-attachments/assets/b19f294b-ce95-47eb-81c8-8549ca906444" />

18. after running cat on the file, the user in question is slade. it appears in a context of "Arrow" lore
<img width="946" height="572" alt="image" src="https://github.com/user-attachments/assets/6add8b21-ba45-48b9-9802-f201c691ddbf" />

19. Using ssh to log in to slade account, and thehood password
<img width="751" height="513" alt="image" src="https://github.com/user-attachments/assets/b1193b3b-a680-456e-a24c-2e5935b8a321" />

20. After logging in, run ls -al to see the files available. run a file called user.txt and the first flag appears
<img width="560" height="284" alt="image" src="https://github.com/user-attachments/assets/123750b1-4489-4636-9f1f-7fe26b368fe0" />

21. TryHackMe says that there is another flag that only appeared on th root account. Run pkexec binbash to enter root state
<img width="503" height="262" alt="image" src="https://github.com/user-attachments/assets/a4845126-09bf-4641-9c65-f1791825f6bd" />

22. after scanning the account with ls -al, the root file appeared. run the cat command and the root flag appeared
<img width="833" height="297" alt="image" src="https://github.com/user-attachments/assets/badb5175-a674-45c0-b9e0-7c7ac4661b7c" />
