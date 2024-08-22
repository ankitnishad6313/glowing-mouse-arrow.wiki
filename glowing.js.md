$(document).ready(function () {
  $(document).on("mousemove", function (e) {
    let x = e.pageX;
    let y = e.pageY;
    $(".glowing-circle").offset({ left: x-5,top: y-5 });
  });
});
