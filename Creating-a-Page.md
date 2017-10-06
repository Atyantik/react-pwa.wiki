## Add Component

Add a component that you want in your page to be visible in:  
**app > components > [page-name].js**

    import React, { Component } from "react";
     
    export default class PageComponent extends Component {
      render() {
        return(
            <div>This is a New Page</div>
        );
      }
    } 
## Add Layout (Optional)

You can replace the code in **header.js** and **footer.js** with your own
header and footer (optional).
    
    import React, { Component } from "react";
    import Header from "../header";
    import Footer from "../footer";
      
    export default class Layout extends Component {
      render() {
        return (
          <div>
            <Header />
            {this.props.children}
            <Footer />
          </div>
        );
      }
    }
    
## Add Page routes 

Add the routes to: **src > pages > [page-name].js** in the following format and export them.

    import Page from "../app/components/[page-name]";
    import DefaultLayout from "../app/components/layout";       //Optional
      
    const routes = [
      {
        path: "/",
        exact: true,
        component: Page,
        layout: DefaultLayout,        //Optional
      }
    ];  
      
    export default routes;
    
    
## Update the Routes

Add the page routes to **src > routes.js**

    import { configureRoutes } from "./core/utils/bundler";  
      
    // routes
    import * as Page from "./pages/page";  
      
    export default configureRoutes([
      Page,
    ]);