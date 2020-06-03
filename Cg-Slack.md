We'll work only on PDF service project and test out PDF generation from here only. As a part of it,
1) We have created HTML (for Thymeleaf template), it is only HTML which is converted with existing PDF.
2) We got the data (from three Java object) from Java service and converted into Json which will help to create mock data.
3) We have created all Java classes which will create mock data (in java objects).
4) We'll map these data in Report's object.
5) We are in process to map data against existing PDF (which will help to create thymeleaf tag)
6) We'll create thymeleaf tag and will test in PDF service only (just like test-pdf) step by step as mapping progress.
After complete PDF generation testing in PDF service. We'll create new java service and create HTTP client and test with real data