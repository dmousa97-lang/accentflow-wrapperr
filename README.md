$w.onReady(function () {
  const iframe = $w("#myIframe");
  iframe.src = "https://accentflow.onrender.com";
  iframe.onReady(() => {
    const iframeElement = document.querySelector(`#${iframe.id} iframe`);
    if (iframeElement) {
      iframeElement.setAttribute("allow", "microphone; camera");
      iframeElement.removeAttribute("sandbox");
    }
  });
});
