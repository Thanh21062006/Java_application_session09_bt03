1. API đổi giao diện
   @PostMapping("/change-theme")
   public String changeTheme(@RequestParam("theme") String theme,
   HttpServletResponse response) {

       // Validate đơn giản (tránh người dùng gửi bậy)
       if (!"dark".equals(theme) && !"light".equals(theme)) {
           theme = "light";
       }
    
       Cookie cookie = new Cookie("theme", theme);
    
       cookie.setMaxAge(60 * 60 * 24 * 30); // 30 ngày
       cookie.setHttpOnly(true);            // chống XSS
       cookie.setSecure(true);              // chỉ HTTPS (nên dùng khi deploy)
       cookie.setPath("/");                 // áp dụng toàn site
    
       response.addCookie(cookie);
    
       return "redirect:/";
   }
   2. API trang chủ
      @GetMapping("/")
      public String homePage(
      @CookieValue(value = "theme", defaultValue = "light") String theme,
      Model model) {
    
        // Validate lại lần nữa (defense in depth)
        if (!"dark".equals(theme) && !"light".equals(theme)) {
            theme = "light";
        }

        model.addAttribute("theme", theme);

        return "home-page";
      }