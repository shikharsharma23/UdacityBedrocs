{\rtf1\ansi\ansicpg1252\cocoartf2869
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\froman\fcharset0 Times-Roman;\f1\froman\fcharset0 Times-Bold;}
{\colortbl;\red255\green255\blue255;\red0\green0\blue0;}
{\*\expandedcolortbl;;\cssrgb\c0\c0\c0;}
{\*\listtable{\list\listtemplateid1\listhybrid{\listlevel\levelnfc0\levelnfcn0\leveljc0\leveljcn0\levelfollow0\levelstartat1\levelspace360\levelindent0{\*\levelmarker \{decimal\}}{\leveltext\leveltemplateid1\'01\'00;}{\levelnumbers\'01;}\fi-360\li720\lin720 }{\listname ;}\listid1}}
{\*\listoverridetable{\listoverride\listid1\listoverridecount0\ls1}}
\paperw11900\paperh16840\margl1440\margr1440\vieww18200\viewh8400\viewkind0
\deftab720
\pard\pardeftab720\partightenfactor0

\f0\fs24 \cf0 \expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 \
\
\
\
\
\
\pard\pardeftab720\sa298\partightenfactor0

\f1\b\fs36 \cf0 Evaluation Observations\
\pard\pardeftab720\sa240\partightenfactor0

\f0\b0\fs24 \cf0 The Bedrock Flow was evaluated using Bedrock Evaluations with the Builtin.Correctness metric and Amazon Nova Pro as the evaluator model.\
Three representative test cases were included:\
\pard\tx220\tx720\pardeftab720\li720\fi-720\partightenfactor0
\ls1\ilvl0\cf0 \kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	1	}\expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 Bug report submission\
\ls1\ilvl0\kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	2	}\expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 Platform FAQ question\
\ls1\ilvl0\kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	3	}\expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 Other customer support request\
\pard\pardeftab720\sa240\partightenfactor0
\cf0 The bug-report path successfully created a support ticket and returned a ticket ID and OPEN status.\
The other-request path correctly redirected the user to the support phone line.\
The platform-question path produced a response but could be improved by providing more specific FAQ answers rather than a generic FAQ prompt. Future improvements would include expanding the FAQ prompt and adding additional test cases for ambiguous customer requests.\
Overall, the evaluation workflow completed successfully and confirmed that routing and response generation were functioning across all branches of the flow.\
\pard\pardeftab720\partightenfactor0
\cf0 Score was 0.83, just small prompt tuning on fan will take it to 1\
}