## Add Component

Add a component that you want in your page to be visible in:  
**app > components > hello > world.js**

    import React, { Component } from "react";
     
    export default class HelloWorld extends Component {
      render() {
        return(
            <div>Hello World</div>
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

Add the routes to: **src > pages > hello-world.js** in the following format and export them.

    import HelloWorld from "../app/components/hello-world";
    import DefaultLayout from "../app/components/layout";       //Optional
      
    const routes = [
      {
        path: "/",
        exact: true,
        component: HelloWorld,
        layout: DefaultLayout,        //Optional
      }
    ];  
      
    export default routes;
    
    
## Update the Routes

Add the page routes to **src > routes.js**

    import { configureRoutes } from "./core/utils/bundler";  
      
    // routes
    import * as HelloWorld from "./pages/hello-world";  
      
    export default configureRoutes([
      HelloWorld,
    ]);